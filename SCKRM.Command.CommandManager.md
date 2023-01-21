# CommandManager
네임스페이스 - SCKRM.Command  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [sealed](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/sealed)  
타입 - [class](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/class)  
[식별자 이름](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/coding-style/identifier-names) - [CommandManager](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.Command.CommandManager)  
[상속](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/object-oriented/inheritance) - [ManagerBase\<CommandManager\>](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.ManagerBase`1)  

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
### commandDispatcher  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - CommandDispatcher<DefaultCommandSource>  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

설명 없음


### defaultCommandSource  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [DefaultCommandSource](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.Command.DefaultCommandSource)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

설명 없음


### isChatShow  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
set 접근자 - [private](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/private) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

설명 없음


### inputField  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - TMP_InputField  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  

설명 없음


### chat  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [GameObject](https://docs.unity3d.com/ScriptReference/GameObject.html)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  

설명 없음


### commandCanvasGroup  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [CanvasGroup](https://docs.unity3d.com/ScriptReference/CanvasGroup.html)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  

설명 없음



## 필드
없음  

## 이벤트
없음  

## 메소드
### Show  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - UniTask  

설명 없음


### Hide  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - UniTask  

설명 없음


### Execute  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Void](https://docs.microsoft.com/ko-kr/dotnet/api/System.Void?view=netframework-4.8)  

설명 없음

