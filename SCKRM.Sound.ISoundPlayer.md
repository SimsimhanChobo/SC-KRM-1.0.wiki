# ISoundPlayer
네임스페이스 - SCKRM.Sound  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
타입 - [interface](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/interface)  
[식별자 이름](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/coding-style/identifier-names) - [ISoundPlayer](https://github.com/SimsimhanChobo/SC-KRM/wiki/SCKRM.Sound.ISoundPlayer)  

## 설명
사운드 플레이어를 구현하기 위한 인터페이스

## 프로퍼티
### nameSpace  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [String](https://docs.microsoft.com/ko-kr/dotnet/api/System.String?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
재생할 네임스페이스


### key  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [String](https://docs.microsoft.com/ko-kr/dotnet/api/System.String?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
재생할 키


### time  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
시간


### realTime  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
실제 시간


### length  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
곡의 길이


### realLength  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
곡의 실제 길이


### isLooped  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
이 프레임에서 루프가 됬는지 여부


### isPaused  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
일시중지 여부


### pitch  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
피치


### tempo  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
템포


### speed  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
속도


### realSpeed  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
실제 속도


### volume  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
볼륨


### minDistance  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
최소 거리


### maxDistance  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
최대 거리


### panStereo  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
스테레오


### spatial  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
공간


### localPosition  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
좌표

## 필드
없음  

## 이벤트
### timeChanged  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Action](https://docs.microsoft.com/ko-kr/dotnet/api/System.Action?view=netframework-4.8)  
add 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
remove 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
없음


### looped  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Action](https://docs.microsoft.com/ko-kr/dotnet/api/System.Action?view=netframework-4.8)  
add 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
remove 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
없음


### onAudioFilterReadEvent  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [OnAudioFilterReadAction](https://github.com/SimsimhanChobo/SC-KRM/wiki/SCKRM.Sound.OnAudioFilterReadAction)  
add 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
remove 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

### 설명
없음

## 메소드
없음  