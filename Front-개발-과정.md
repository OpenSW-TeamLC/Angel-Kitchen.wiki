# 프로젝트 개요
천사식당 앱의 전반적인 부분 개발  
MVVM 디자인 패턴을 따르며, ViewModel 객체 초기화는 Delegation 패턴, 네트워크 및 로컬 DB 참조는 Repository 패턴을 사용하였다.  
그 외 재사용성이 많은 코드는 확장 함수를 사용하여 Boiler Plate 코드를 줄였다.

# 프로젝트 구조
![struct](https://user-images.githubusercontent.com/28133324/132511814-cbd41343-db85-414b-a5f3-63dee0f26c9d.PNG)
중복 구조를 제거할 필요가 있어 보인다.