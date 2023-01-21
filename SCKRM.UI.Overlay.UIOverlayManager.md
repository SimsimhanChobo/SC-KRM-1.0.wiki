# UIOverlayManager
네임스페이스 - SCKRM.UI.Overlay  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [sealed](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/sealed)  
타입 - [class](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/class)  
[식별자 이름](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/coding-style/identifier-names) - [UIOverlayManager](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.UI.Overlay.UIOverlayManager)  
[상속](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/object-oriented/inheritance) - [ManagerBase\<UIOverlayManager\>](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.ManagerBase`1)  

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
### showedOverlays  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [List\<IUIOverlay\>](https://docs.microsoft.com/ko-kr/dotnet/api/System.Collections.Generic.List-1?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

설명 없음


### isOverlayShow  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

설명 없음



## 필드
없음  

## 이벤트
없음  

## 메소드
없음  