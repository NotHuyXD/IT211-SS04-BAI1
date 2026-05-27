1. Vì sao client nhận về chuỗi [Movie@3a1b2c3d, Movie@4f2e1a0b] thay vì JSON?

Client nhận về chuỗi dạng:

[Movie@3a1b2c3d, Movie@4f2e1a0b]

thay vì JSON vì trong phương thức getMovies(), lập trình viên đã trả về:

return movies.toString();

Trong Java, khi gọi toString() trên một List<Movie>, Java sẽ gọi tiếp toString() của từng đối tượng Movie bên trong danh sách.

Tuy nhiên, class Movie không tự định nghĩa phương thức toString(), nên Java sử dụng phương thức toString() mặc định kế thừa từ class Object.

Dạng mặc định của Object.toString() thường là:

TênClass@MãHash

Ví dụ:

Movie@3a1b2c3d

Vì vậy, danh sách phim không được chuyển thành JSON mà chỉ bị biến thành một chuỗi ký tự thông thường.

2. Nguyên nhân gốc rễ nằm ở đâu?

Nguyên nhân gốc rễ nằm ở dòng code sau:

return movies.toString();

Phương thức getMovies() đang khai báo kiểu trả về là String:

public String getMovies()

Điều này làm cho Spring Boot hiểu rằng controller muốn trả về một chuỗi văn bản, không phải một danh sách đối tượng cần chuyển thành JSON.

Trong REST API, khi dùng @RestController, nếu ta trả về trực tiếp một object hoặc một collection như List<Movie>, Spring Boot sẽ tự động dùng thư viện Jackson để chuyển object đó thành JSON.

Vì vậy, thay vì trả về String, phương thức nên trả về:

public List<Movie> getMovies()