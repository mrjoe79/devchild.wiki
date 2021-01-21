Welcome to the devchild wiki!
객체
- 학생
- 밥
- 버스
- 학교

클래스
- 객체를 표현할 이름
- student

멤버변수
- 클래스의 속성
- studentID, grade 등
    int studentID;
    String studentName;
    int grade;
    String address;

메서드(멤버함수)
1) 멤버변수를 사용하여 클래스 기능을 구현하는 것
- 매개변수(인자)가 없는경우,
    public void showStudentInfo() {
        System.out.println(studentName + "," + address);
- 매개변수(인자)가 있는경우,
    int add (int num1, int num2) {
        int result;
        result = num1 + num2;
        return result;
    }
- 반환값(return)이 없는 경우
void printGreeting(String name) {
    System.out.println(name + "님 안녕하세요");
}
2) 성적을 더한다, 거리를 더한다, 숫자를 입력받아 더한다
- 더하기 함수필요

패키지
- 클래스의 묶음을 말하며, 소스코드별 계층 구조로 관리
