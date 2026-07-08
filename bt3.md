Đoạn code ban đầu có nhiều vấn đề nghiêm trọng nếu đưa vào hệ thống ngân hàng thực tế:



Transaction (Giao dịch): Không có quản lý giao dịch. Nếu save(from) thành công nhưng save(to) thất bại, hệ thống sẽ mất tính nguyên tử (Atomicity), dẫn đến sai lệch số dư.



Validation dữ liệu đầu vào: Không kiểm tra null khi tìm tài khoản, không kiểm tra số tiền âm, không kiểm tra số dư đủ để chuyển.



Exception Handling: Không bắt và ném Exception phù hợp, dễ gây crash toàn hệ thống.



Logging: Không có log, khó truy vết khi xảy ra lỗi hoặc gian lận.



Chuỗi Prompt cải tiến đầu ra

Vòng 1 (Robustness)

"Hãy cải tiến hàm transfer trong AccountService để bổ sung kiểm tra null cho tài khoản, kiểm tra số tiền âm, kiểm tra số dư không đủ. Nếu vi phạm, ném Custom Exception tương ứng (AccountNotFoundException, InvalidAmountException, InsufficientBalanceException)."



Vòng 2 (Maintainability / Clean Code)

"Hãy tích hợp @Transactional của Spring Boot để đảm bảo tính ACID cho hàm transfer. Đồng thời sử dụng Lombok (@Slf4j) để log thông tin giao dịch (thành công/thất bại). Viết lại code sạch sẽ, dễ bảo trì."



Vòng 3 (Context-specific Tuning)

"Hãy viết hàm transfer trả về đối tượng TransactionResult chứa thông tin trạng thái giao dịch (success/failure, message, amount). Đồng thời viết JUnit Test cho trường hợp chuyển tiền thất bại do không đủ số dư."



import lombok.extern.slf4j.Slf4j;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



import java.util.Optional;



@Service

@Slf4j

public class AccountService {



&#x20;   private final AccountRepository accountRepository;



&#x20;   public AccountService(AccountRepository accountRepository) {

&#x20;       this.accountRepository = accountRepository;

&#x20;   }



&#x20;   @Transactional

&#x20;   public TransactionResult transfer(Long fromAccountId, Long toAccountId, double amount) {

&#x20;       if (amount <= 0) {

&#x20;           throw new InvalidAmountException("Số tiền phải lớn hơn 0");

&#x20;       }



&#x20;       Account from = accountRepository.findById(fromAccountId)

&#x20;               .orElseThrow(() -> new AccountNotFoundException("Không tìm thấy tài khoản nguồn"));

&#x20;       Account to = accountRepository.findById(toAccountId)

&#x20;               .orElseThrow(() -> new AccountNotFoundException("Không tìm thấy tài khoản đích"));



&#x20;       if (from.getBalance() < amount) {

&#x20;           throw new InsufficientBalanceException("Số dư không đủ để thực hiện giao dịch");

&#x20;       }



&#x20;       from.setBalance(from.getBalance() - amount);

&#x20;       to.setBalance(to.getBalance() + amount);



&#x20;       accountRepository.save(from);

&#x20;       accountRepository.save(to);



&#x20;       log.info("Chuyển tiền thành công: {} VND từ Account {} sang Account {}",

&#x20;               amount, fromAccountId, toAccountId);



&#x20;       return new TransactionResult(true, "Giao dịch thành công", amount);

&#x20;   }

}



// TransactionResult class

public class TransactionResult {

&#x20;   private boolean success;

&#x20;   private String message;

&#x20;   private double amount;



&#x20;   public TransactionResult(boolean success, String message, double amount) {

&#x20;       this.success = success;

&#x20;       this.message = message;

&#x20;       this.amount = amount;

&#x20;   }



&#x20;   // getters \& setters

}



// Custom Exceptions

public class AccountNotFoundException extends RuntimeException {

&#x20;   public AccountNotFoundException(String msg) { super(msg); }

}



public class InvalidAmountException extends RuntimeException {

&#x20;   public InvalidAmountException(String msg) { super(msg); }

}



public class InsufficientBalanceException extends RuntimeException {

&#x20;   public InsufficientBalanceException(String msg) { super(msg); }

}





import org.junit.jupiter.api.Assertions;

import org.junit.jupiter.api.Test;

import org.mockito.Mockito;



import java.util.Optional;



public class AccountServiceTest {



&#x20;   @Test

&#x20;   public void testTransferFailDueToInsufficientBalance() {

&#x20;       AccountRepository mockRepo = Mockito.mock(AccountRepository.class);



&#x20;       Account from = new Account();

&#x20;       from.setId(1L);

&#x20;       from.setBalance(1000);



&#x20;       Account to = new Account();

&#x20;       to.setId(2L);

&#x20;       to.setBalance(500);



&#x20;       Mockito.when(mockRepo.findById(1L)).thenReturn(Optional.of(from));

&#x20;       Mockito.when(mockRepo.findById(2L)).thenReturn(Optional.of(to));



&#x20;       AccountService service = new AccountService(mockRepo);



&#x20;       Assertions.assertThrows(InsufficientBalanceException.class, () -> {

&#x20;           service.transfer(1L, 2L, 2000);

&#x20;       });

&#x20;   }

}



