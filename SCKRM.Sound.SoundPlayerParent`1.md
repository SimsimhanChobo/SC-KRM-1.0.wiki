# SoundPlayerParent
네임스페이스 - SCKRM.Sound  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
타입 - [class](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/class)  
[식별자 이름](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/coding-style/identifier-names) - [SoundPlayerParent\<MetaData\>](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.Sound.SoundPlayerParent`1)  
[상속](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/object-oriented/inheritance) - [ObjectPooling](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.Object.ObjectPooling)  
[제네릭 제약 조건](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/types/generics) - where MetaData : [SoundMetaDataParent](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.Resource.SoundMetaDataParent)   

## 설명
내장 사운드 플레이어

## 프로퍼티
### soundData  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [SoundData\<MetaData\>](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.Resource.SoundData`1)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
set 접근자 - [protected](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/protected)  

설명 없음


### customSoundData  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [SoundData\<MetaData\>](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.Resource.SoundData`1)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  

설명 없음


### metaData  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [MetaData](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.Sound.MetaData)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
set 접근자 - [protected](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/protected)  

설명 없음


### key  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [String](https://docs.microsoft.com/ko-kr/dotnet/api/System.String?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  

재생할 사운드 키


### nameSpace  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [String](https://docs.microsoft.com/ko-kr/dotnet/api/System.String?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  

재생할 사운드 네임스페이스


### time  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

시간


### realTime  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

실제 시간


### length  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

곡의 길이


### realLength  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

곡의 실제 길이


### loop  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  

루프 가능 여부


### isLooped  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
set 접근자 - [protected](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/protected) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

이 프레임에서 루프가 됬는지 여부


### isPaused  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

일시중지 여부


### pitch  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  

피치


### tempo  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  

템포


### speed  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

속도


### realSpeed  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  

실제 속도


### volume  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  

볼륨


### minDistance  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  

최소 거리


### maxDistance  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  

최대 거리


### panStereo  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  

스테레오


### spatial  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  

공간


### localPosition  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  

좌표



## 필드
### _timeChanged  
엑세스 한정자 - [protected](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/protected)  
타입 - [Action](https://docs.microsoft.com/ko-kr/dotnet/api/System.Action?view=netframework-4.8)  

설명 없음


### _looped  
엑세스 한정자 - [protected](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/protected)  
타입 - [Action](https://docs.microsoft.com/ko-kr/dotnet/api/System.Action?view=netframework-4.8)  

설명 없음



## 이벤트
### timeChanged  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Action](https://docs.microsoft.com/ko-kr/dotnet/api/System.Action?view=netframework-4.8)  
add 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
remove 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  

설명 없음


### looped  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [Action](https://docs.microsoft.com/ko-kr/dotnet/api/System.Action?view=netframework-4.8)  
add 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
remove 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  

설명 없음


### onAudioFilterReadEvent  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public)  
타입 - [OnAudioFilterReadAction](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.Sound.OnAudioFilterReadAction)  
add 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
remove 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  

설명 없음

## 메소드
### OnAudioFilterReadInvoke  
엑세스 한정자 - [protected](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/protected) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
반환 타입 - [Void](https://docs.microsoft.com/ko-kr/dotnet/api/System.Void?view=netframework-4.8)  

설명 없음


### Refresh  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [abstract](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/abstract)  
반환 타입 - [Void](https://docs.microsoft.com/ko-kr/dotnet/api/System.Void?view=netframework-4.8)  

새로고침


### OnDestroy  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [virtual](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/virtual)  
반환 타입 - [Void](https://docs.microsoft.com/ko-kr/dotnet/api/System.Void?view=netframework-4.8)  

설명 없음

