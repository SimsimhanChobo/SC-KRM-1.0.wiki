# UIManager
네임스페이스 - SCKRM.UI  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [sealed](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/sealed)  
타입 - [class](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/class)  
[식별자 이름](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/coding-style/identifier-names) - [UIManager](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.UI.UIManager)  
[상속](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/object-oriented/inheritance) - [ManagerBase\<UIManager\>](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.ManagerBase`1)  

## 설명
UI를 관리하는 클래스 입니다

## 프로퍼티
### currentGuiSize  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
set 접근자 - [private](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/private) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

현재 GUI 크기


### scaleAccordingToScreenSize  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
set 접근자 - [private](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/private) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

설명 없음


### kernelCanvas  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Canvas](https://docs.unity3d.com/ScriptReference/Canvas.html)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  

설명 없음


### kernelCanvasBackground  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Graphic](https://docs.unity3d.com/ScriptReference/UI.Graphic.html)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  

설명 없음


### kernelCanvasUI  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [RectTransform](https://docs.unity3d.com/ScriptReference/RectTransform.html)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  

설명 없음


### exceptionText  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - TMP_Text  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  

설명 없음



## 필드
없음  

## 이벤트
### homeEvent  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Action](https://docs.microsoft.com/ko-kr/dotnet/api/System.Action?view=netframework-4.8)  
add 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
remove 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

설명 없음

## 메소드
### BackEventInvoke  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Void](https://docs.microsoft.com/ko-kr/dotnet/api/System.Void?view=netframework-4.8)  

뒤로가기 이벤트


### HomeEventInvoke  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Void](https://docs.microsoft.com/ko-kr/dotnet/api/System.Void?view=netframework-4.8)  

홈 이벤트


### BackEventAdd  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Void](https://docs.microsoft.com/ko-kr/dotnet/api/System.Void?view=netframework-4.8)  

뒤로가기 이벤트 추가


### BackEventRemove  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Void](https://docs.microsoft.com/ko-kr/dotnet/api/System.Void?view=netframework-4.8)  

뒤로가기 이벤트 삭제


### BackEventAllRemove  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Void](https://docs.microsoft.com/ko-kr/dotnet/api/System.Void?view=netframework-4.8)  

설명 없음

