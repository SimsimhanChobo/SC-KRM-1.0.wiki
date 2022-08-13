# ObjectPooling
네임스페이스 - SCKRM.Object  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [class](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/class)  
[식별자 이름](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/coding-style/identifier-names) - [ObjectPooling](https://github.com/SimsimhanChobo/SC-KRM/wiki/SCKRM.Object.ObjectPooling)  
[상속](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/object-oriented/inheritance) - [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  

## 설명
오브젝트 풀링으로 생성된 오브젝트를 관리하는 클래스 입니다

## 프로퍼티
### objectKey  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [String](https://docs.microsoft.com/ko-kr/dotnet/api/System.String?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  

### 설명
오브젝트 키


### isRemoved  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  

### 설명
삭제 여부


### isActived  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
set 접근자 - [private](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/private)  

### 설명
활성화 여부


### refreshableObjects  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [IRefreshable[]](https://github.com/SimsimhanChobo/SC-KRM/wiki/SCKRM.IRefreshable[])  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  

### 설명
새로고침 가능한 오브젝트들을 가져옵니다



## 필드
없음  

## 이벤트
없음  

## 메소드
### OnCreate  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
반환 타입 - [Void](https://docs.microsoft.com/ko-kr/dotnet/api/System.Void?view=netframework-4.8)  

### 설명
없음


### Remove  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
반환 타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  

### 설명
오브젝트 삭제

