# LoadingAni
네임스페이스 - SCKRM.Loading  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [sealed](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/sealed)  
타입 - [class](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/class)  
[식별자 이름](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/coding-style/identifier-names) - [LoadingAni](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.Loading.LoadingAni)  
[상속](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/object-oriented/inheritance) - [ObjectPoolingBase](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.Object.ObjectPoolingBase)  

## 설명
오브젝트 풀링으로 생성된 오브젝트를 관리하는 클래스 입니다

## 프로퍼티
### progress  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  

설명 없음


### maxProgress  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  

설명 없음


### startAni  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  

설명 없음


### endAni  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  

설명 없음


### isStartAniEnd  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
set 접근자 - [private](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/private)  

설명 없음


### isLoadingEnd  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
set 접근자 - [private](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/private)  

설명 없음


### isLongLoadingAniEnd  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
set 접근자 - [private](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/private)  

설명 없음



## 필드
없음  

## 이벤트
### startAniEndAction  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Action](https://docs.microsoft.com/ko-kr/dotnet/api/System.Action?view=netframework-4.8)  
add 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
remove 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  

설명 없음


### endAniEndAction  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Action](https://docs.microsoft.com/ko-kr/dotnet/api/System.Action?view=netframework-4.8)  
add 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
remove 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  

설명 없음


### loadingEndAction  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Action](https://docs.microsoft.com/ko-kr/dotnet/api/System.Action?view=netframework-4.8)  
add 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
remove 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  

설명 없음

## 메소드
없음  