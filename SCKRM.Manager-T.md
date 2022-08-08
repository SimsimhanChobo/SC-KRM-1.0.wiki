# Manager
네임스페이스 - SCKRM  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [class](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/class)  
[식별자 이름](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/coding-style/identifier-names) - [Manager\<T\>](https://github.com/SimsimhanChobo/SC-KRM/wiki/SCKRM.Manager-T)  
[상속](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/object-oriented/inheritance) - [MonoBehaviour](https://docs.unity3d.com/kr/2021.3/ScriptReference/MonoBehaviour.html)  
[제네릭](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/types/generics) - T : [MonoBehaviour](https://docs.unity3d.com/kr/2021.3/ScriptReference/MonoBehaviour.html)

## 설명
싱글톤을 자동화하기 위해 존재합니다

사용 예시:
```C#
void Awake()
{
  if (SingletonCheck(this))
  {
    //Code
  }
}
```

## 변수 (프로퍼티)
없음

## [정적](https://docs.microsoft.com/ko-kr/dotnet/csharp/programming-guide/classes-and-structs/static-classes-and-static-class-members) 변수 (프로퍼티)
### instance  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [T](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/types/generics)  

### 설명
싱글톤의 인스턴스입니다

## 메소드
없음

## [정적](https://docs.microsoft.com/ko-kr/dotnet/csharp/programming-guide/classes-and-structs/static-classes-and-static-class-members) 메소드
### SingletonCheck([T](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/types/generics) [manager](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/coding-style/identifier-names))  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [bool](https://docs.microsoft.com/ko-kr/dotnet/api/system.boolean?view=netframework-4.8)  

### 설명
싱글톤을 초기화합니다  