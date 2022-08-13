# CustomAllRenderer
네임스페이스 - SCKRM.Renderer  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
타입 - [class](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/class)  
[식별자 이름](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/coding-style/identifier-names) - [CustomAllRenderer](https://github.com/SimsimhanChobo/SC-KRM/wiki/SCKRM.Renderer.CustomAllRenderer)  
[상속](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/object-oriented/inheritance) - [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  

## 설명
모든 렌더러들의 부모

## 프로퍼티
### nameSpace  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [String](https://docs.microsoft.com/ko-kr/dotnet/api/System.String?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  

### 설명
렌더링 할 파일의 네임스페이스 (Thread-safe)


### path  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [String](https://docs.microsoft.com/ko-kr/dotnet/api/System.String?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  

### 설명
렌더링 할 파일의 경로 (Thread-safe)


### nameSpacePathPair  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [NameSpacePathPair](https://github.com/SimsimhanChobo/SC-KRM/wiki/SCKRM.Renderer.NameSpacePathPair)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  

### 설명
네임스페이스랑 경로랑 동시에 설정할 수 있습니다 (Thread-safe)



## 필드
없음  

## 이벤트
없음  

## 메소드
### Refresh  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
반환 타입 - [Void](https://docs.microsoft.com/ko-kr/dotnet/api/System.Void?view=netframework-4.8)  

### 설명
렌더러를 새로 고칩니다

