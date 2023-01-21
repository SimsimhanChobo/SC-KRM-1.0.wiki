# ManagerBase
네임스페이스 - SCKRM  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
타입 - [class](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/class)  
[식별자 이름](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/coding-style/identifier-names) - [ManagerBase\<T\>](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.ManagerBase`1)  
[상속](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/object-oriented/inheritance) - [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  
[제네릭 제약 조건](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/types/generics) - where T : [ManagerBase\<T\>](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.ManagerBase`1)   

## 설명
싱글톤을 자동화하는 클래스 입니다  
  
예시 코드:    
```C#  
void Awake()  
{  
    if (SingletonCheck(this))  
    {  
        //your code...  
    }  
}  
```

## 프로퍼티
### instance  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [T](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.T)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
set 접근자 - [private](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/private) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

싱글톤의 인스턴스를 가져옵니다



## 필드
없음  

## 이벤트
없음  

## 메소드
### SingletonCheck  
엑세스 한정자 - [protected](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/protected) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  

싱글톤을 초기화 합니다

