
#       BÀI TẬP 1


**Phương án lựa chọn: B**

### Vì sao B tối ưu nhất

Xét theo 4 cấu phần kỹ thuật, B là prompt cân bằng và chặt nhất:

**1) Input**
B mô tả rõ dữ liệu vào là **chuỗi XML**, nêu luôn cấu trúc mỗi giao dịch gồm `id`, `amount`, `status`. Điều này giúp AI không phải đoán schema.

**2) Processing**
B ràng buộc rất cụ thể:

* dùng thư viện XML tích hợp của Java,
* kiểm duyệt `amount > 0`,
* `id` không null/rỗng,
* ném `InvalidTransactionException` khi dữ liệu không hợp lệ,
* xử lý lỗi XML parse an toàn.

Đây là phần quan trọng nhất vì nó ép AI đi đúng luồng xử lý và không bỏ sót lỗi biên.

**3) Output**
B chỉ rõ đầu ra là `List<TransactionDTO>` và còn định nghĩa luôn `TransactionDTO` bằng `record` của Java 17. Nhờ vậy AI dễ sinh code đúng kiểu dữ liệu, đúng chuẩn Java 17.

**4) Language**
B chỉ định rõ **Java 17**, nên AI sẽ ưu tiên cú pháp hiện đại như `record`, `List<>`, exception handling rõ ràng.

**Dry-run CoT**
Phần yêu cầu phác thảo thuật toán và chạy thử với XML lỗi giúp AI tự kiểm tra logic trước khi sinh code, đặc biệt hữu ích với case XML thiếu thẻ đóng `</id>`. Đây là điểm rất mạnh vì nó giảm nguy cơ code “đúng cú pháp nhưng sai logic”.


### Vì sao loại trừ A

A quá chung chung:

* không nêu rõ schema XML,
* không chỉ định `amount > 0`,
* không yêu cầu `id` không rỗng,
* không nói rõ kiểu đầu ra,
* không chỉ ra cách xử lý lỗi XML parse,
* “bắt các lỗi dữ liệu” là quá mơ hồ.

Khi AI nhận prompt kiểu này, kết quả rất dễ thiếu validate hoặc xử lý lỗi hời hợt.

### Vì sao loại trừ C

C không phù hợp yêu cầu:

* dùng **Spring XML Reader** trong khi đề không yêu cầu Spring,
* dùng **Stream API song song** là thừa và có thể làm phức tạp logic,
* “bỏ qua các dòng lỗi” **mâu thuẫn** với yêu cầu phải ném `InvalidTransactionException`,
* còn “lưu thẳng vào database” là vượt phạm vi bài toán,
* nhấn mạnh hiệu năng làm lệch mục tiêu chính là **đọc XML + validate + map DTO**.

Nói ngắn gọn, C quá nặng framework, sai trọng tâm, và có nguy cơ sinh ra code không đúng nghiệp vụ.


## Mã nguồn Java 17 hoàn chỉnh

```
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.Node;
import org.w3c.dom.NodeList;

import javax.xml.XMLConstants;
import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;
import java.io.ByteArrayInputStream;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.List;

import org.xml.sax.SAXException;

public class TransactionXmlParser {

    public record TransactionDTO(String id, double amount, String status) {}

    public static class InvalidTransactionException extends Exception {
        public InvalidTransactionException(String message) {
            super(message);
        }

        public InvalidTransactionException(String message, Throwable cause) {
            super(message, cause);
        }
    }

    public static List<TransactionDTO> parseTransactions(String xml)
            throws InvalidTransactionException {

        if (xml == null || xml.isBlank()) {
            throw new InvalidTransactionException("XML đầu vào không được rỗng.");
        }

        try {
            DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
            factory.setNamespaceAware(false);
            factory.setXIncludeAware(false);
            factory.setExpandEntityReferences(false);

            // Chặn XXE cơ bản
            factory.setFeature(XMLConstants.FEATURE_SECURE_PROCESSING, true);
            factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
            factory.setFeature("http://xml.org/sax/features/external-general-entities", false);
            factory.setFeature("http://xml.org/sax/features/external-parameter-entities", false);

            DocumentBuilder builder = factory.newDocumentBuilder();
            Document document = builder.parse(
                    new ByteArrayInputStream(xml.getBytes(StandardCharsets.UTF_8))
            );

            document.getDocumentElement().normalize();

            NodeList transactionNodes = document.getElementsByTagName("transaction");
            List<TransactionDTO> result = new ArrayList<>();

            for (int i = 0; i < transactionNodes.getLength(); i++) {
                Node node = transactionNodes.item(i);
                if (node.getNodeType() != Node.ELEMENT_NODE) {
                    continue;
                }

                Element transactionElement = (Element) node;

                String id = getDirectChildText(transactionElement, "id");
                String amountText = getDirectChildText(transactionElement, "amount");
                String status = getDirectChildText(transactionElement, "status");

                if (id == null || id.isBlank()) {
                    throw new InvalidTransactionException(
                            "id không được null hoặc rỗng tại giao dịch thứ " + (i + 1)
                    );
                }

                if (amountText == null || amountText.isBlank()) {
                    throw new InvalidTransactionException(
                            "amount bị thiếu tại giao dịch thứ " + (i + 1)
                    );
                }

                final double amount;
                try {
                    amount = Double.parseDouble(amountText.trim());
                } catch (NumberFormatException e) {
                    throw new InvalidTransactionException(
                            "amount không phải là số hợp lệ tại giao dịch thứ " + (i + 1),
                            e
                    );
                }

                if (amount <= 0) {
                    throw new InvalidTransactionException(
                            "amount phải lớn hơn 0 tại giao dịch thứ " + (i + 1)
                    );
                }

                result.add(new TransactionDTO(
                        id.trim(),
                        amount,
                        status == null ? null : status.trim()
                ));
            }

            return result;

        } catch (ParserConfigurationException | SAXException | IOException e) {
            throw new InvalidTransactionException("Lỗi phân tích cú pháp XML.", e);
        }
    }

    private static String getDirectChildText(Element parent, String childTagName) {
        NodeList children = parent.getChildNodes();

        for (int i = 0; i < children.getLength(); i++) {
            Node child = children.item(i);
            if (child.getNodeType() == Node.ELEMENT_NODE
                    && childTagName.equals(child.getNodeName())) {
                return child.getTextContent();
            }
        }
        return null;
    }

    // Ví dụ chạy thử nhanh
    public static void main(String[] args) {
        String xml = """
                <transactions>
                    <transaction>
                        <id>TXN001</id>
                        <amount>150.75</amount>
                        <status>SUCCESS</status>
                    </transaction>
                    <transaction>
                        <id>TXN002</id>
                        <amount>200</amount>
                        <status>PENDING</status>
                    </transaction>
                </transactions>
                """;

        try {
            List<TransactionDTO> transactions = parseTransactions(xml);
            transactions.forEach(System.out::println);
        } catch (InvalidTransactionException e) {
            System.out.println("Lỗi: " + e.getMessage());
        }
    }
}
```
