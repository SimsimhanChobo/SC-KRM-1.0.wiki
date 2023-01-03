# VirtualMachineDetector
네임스페이스 - SCKRM.VM  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [class](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/class)  
[식별자 이름](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/coding-style/identifier-names) - [VirtualMachineDetector](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.VM.VirtualMachineDetector)  
[상속](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/object-oriented/inheritance) - [Object](https://docs.microsoft.com/ko-kr/dotnet/api/System.Object?view=netframework-4.8)  

## 설명
가상 머신을 감지하는 클래스 입니다

## 프로퍼티
없음  

## 필드
없음  

## 이벤트
없음  

## 메소드
### HardwareDetection  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  

하드웨어를 확인하는 방식으로 가상 머신을 감지합니다 (윈도우 전용)


### ProcessDetection  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  

프로세서를 확인하는 방식으로 가상 머신을 감지합니다


### FileDetection  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  

폴더 / 파일을 확인하는 방식으로 가상 머신을 감지합니다

