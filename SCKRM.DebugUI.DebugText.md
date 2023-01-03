# DebugText
네임스페이스 - SCKRM.DebugUI  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [sealed](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/sealed)  
타입 - [class](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/class)  
[식별자 이름](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/coding-style/identifier-names) - [DebugText](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.DebugUI.DebugText)  
[상속](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/object-oriented/inheritance) - [UI](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.UI.UI)  

## 설명
F3 디버그 모드의 텍스트를 관리하는 클래스 입니다

## 프로퍼티
### leftFastString  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [FastString](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.Text.FastString)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

F3 디버그 모드의 왼쪽 텍스트를 표시하기 위한 FastString 인스턴스를 가져옵니다


### rightFastString  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [FastString](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.Text.FastString)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

F3 디버그 모드의 오른쪽 텍스트를 표시하기 위한 FastString 인스턴스를 가져옵니다


### leftText  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - TMP_Text  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  

왼쪽 텍스트 컴포넌트를 가져옵니다


### rightText  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - TMP_Text  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  

오른쪽 텍스트 컴포넌트를 가져옵니다



## 필드
없음  

## 이벤트
### leftDebugText  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [DebugTextAction](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.DebugUI.DebugTextAction)  
add 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
remove 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

F3 디버그 모드의 왼쪽 텍스트가 새로고침될때 호출되는 이벤트입니다


### rightDebugText  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [DebugTextAction](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.DebugUI.DebugTextAction)  
add 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
remove 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

F3 디버그 모드의 오른쪽 텍스트가 새로고침될때 호출되는 이벤트입니다

## 메소드
### LeftRefresh  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
반환 타입 - [Void](https://docs.microsoft.com/ko-kr/dotnet/api/System.Void?view=netframework-4.8)  

왼쪽 텍스트를 새로고칩니다


### Refresh  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
반환 타입 - [Void](https://docs.microsoft.com/ko-kr/dotnet/api/System.Void?view=netframework-4.8)  

모든 텍스트를 새로고칩니다


### LabelValue  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Void](https://docs.microsoft.com/ko-kr/dotnet/api/System.Void?view=netframework-4.8)  

라벨을 만듭니다  
  
예시 코드:  
```C#  
LabelValue("Delta Time", Kernel.deltaTime, fastString);  
//결과: Delta Time - 0.016666666  
```  



### <Awake>g__LeftDebug|19_0  
엑세스 한정자 - [internal](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/internal) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Void](https://docs.microsoft.com/ko-kr/dotnet/api/System.Void?view=netframework-4.8)  

설명 없음


### <Awake>g__RightDebug|19_1  
엑세스 한정자 - [internal](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/internal) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Void](https://docs.microsoft.com/ko-kr/dotnet/api/System.Void?view=netframework-4.8)  

설명 없음

