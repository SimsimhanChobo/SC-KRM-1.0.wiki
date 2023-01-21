# SoundManager
네임스페이스 - SCKRM.Sound  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [sealed](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/sealed)  
타입 - [class](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/class)  
[식별자 이름](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/coding-style/identifier-names) - [SoundManager](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.Sound.SoundManager)  
[상속](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/object-oriented/inheritance) - [ManagerBase\<SoundManager\>](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.ManagerBase`1)  

## 설명
사운드를 관리하는 클래스 입니다

## 프로퍼티
### audioMixerGroup  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [AudioMixerGroup](https://docs.unity3d.com/ScriptReference/Audio.AudioMixerGroup.html)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  

설명 없음


### soundList  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [List\<SoundPlayer\>](https://docs.microsoft.com/ko-kr/dotnet/api/System.Collections.Generic.List-1?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

현재 재생되고 있는 사운드 리스트


### nbsList  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [List\<NBSPlayer\>](https://docs.microsoft.com/ko-kr/dotnet/api/System.Collections.Generic.List-1?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

현재 재생되고 있는 NBS 리스트


### useTempo  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
set 접근자 - [private](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/private) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

템포 기능을 사용 가능한지 여부



## 필드
### maxSoundCount  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [const](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/const)  
타입 - [Int32](https://docs.microsoft.com/ko-kr/dotnet/api/System.Int32?view=netframework-4.8)  

설명 없음


### maxNBSCount  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [const](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/const)  
타입 - [Int32](https://docs.microsoft.com/ko-kr/dotnet/api/System.Int32?view=netframework-4.8)  

설명 없음



## 이벤트
없음  

## 메소드
### SoundRefresh  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Void](https://docs.microsoft.com/ko-kr/dotnet/api/System.Void?view=netframework-4.8)  

모든 사운드 플레이어 새로고침


### PlaySound  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [SoundPlayer](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.Sound.SoundPlayer)  

소리를 재생합니다


### StopSound  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Int32](https://docs.microsoft.com/ko-kr/dotnet/api/System.Int32?view=netframework-4.8)  

소리를 중지합니다


### StopSoundAll  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Int32](https://docs.microsoft.com/ko-kr/dotnet/api/System.Int32?view=netframework-4.8)  

모든 오디오를 중지


### StopSoundAll  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Int32](https://docs.microsoft.com/ko-kr/dotnet/api/System.Int32?view=netframework-4.8)  

모든 효과음 또는 BGM 중지


### PlayNBS  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [NBSPlayer](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.NBS.NBSPlayer)  

소리를 재생합니다


### StopNBS  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Int32](https://docs.microsoft.com/ko-kr/dotnet/api/System.Int32?view=netframework-4.8)  

NBS 중지


### StopNBSAll  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Int32](https://docs.microsoft.com/ko-kr/dotnet/api/System.Int32?view=netframework-4.8)  

모든 NBS 중지


### StopNBSAll  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Int32](https://docs.microsoft.com/ko-kr/dotnet/api/System.Int32?view=netframework-4.8)  

모든 NBS 효과음 또는 NBS 중지

