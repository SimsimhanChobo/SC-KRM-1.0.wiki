# CompressFileManager
네임스페이스 - SCKRM.Compress  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [class](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/class)  
[식별자 이름](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/coding-style/identifier-names) - [CompressFileManager](https://github.com/SimsimhanChobo/SC-KRM/wiki/SCKRM.Compress.CompressFileManager)  
[상속](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/object-oriented/inheritance) - [Object](https://docs.microsoft.com/ko-kr/dotnet/api/System.Object?view=netframework-4.8)  

## 설명
압축 파일 관련 메소드가 있는 클래스입니다

## 프로퍼티
없음  

## 필드
없음  

## 이벤트
없음  

## 메소드
### CompressZipFile  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  

### 설명
파일을 압축합니다  
  
예시 코드:  
```C#  
void Awake()  
{  
    //C:/Users/Simsimhan Chobo/Documents 폴더 안에 있는 모든 파일을 0807 암호로 압축한다음 C:/Users/Simsimhan Chobo/Downloads 폴더에 압축 파일을 저장합니다  
    CompressZipFile("C:/Users/Simsimhan Chobo/Documents", "C:/Users/Simsimhan Chobo/Downloads", "0807");  
}  
```  



### DecompressZipFile  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  

### 설명
압축을 해제합니다  
  
예시 코드:  
```C#  
void Awake()  
{  
    //C:/Users/Simsimhan Chobo/Downloads/kurumi-chan.zip 파일을 0807 암호로 압축 해제한 다음 C:/Users/Simsimhan Chobo/Documents/kurumi-chan 폴더에 압축 해제한 파일들을 저장합니다  
    DecompressZipFile("C:/Users/Simsimhan Chobo/Documents", "C:/Users/Simsimhan Chobo/Downloads", "0807");  
}  
```  


