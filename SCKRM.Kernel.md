# Kernel
네임스페이스 - SCKRM  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [sealed](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/sealed)  
타입 - [class](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/class)  
[식별자 이름](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/coding-style/identifier-names) - [Kernel](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.Kernel)  
[상속](https://docs.microsoft.com/ko-kr/dotnet/csharp/fundamentals/object-oriented/inheritance) - [ManagerBase\<Kernel\>](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.ManagerBase`1)  

## 설명
총 관리자

## 프로퍼티
### sckrmVersion  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Version](https://github.com/SimsimhanChobo/SC-KRM-1.0/wiki/SCKRM.Version)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

현재 SC KRM 버전


### fps  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
set 접근자 - [private](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/private) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

현재 FPS


### deltaTime  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
set 접근자 - [private](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/private) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

현재 델타타임


### fpsDeltaTime  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
set 접근자 - [private](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/private) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

현재 FPS 델타타임


### unscaledDeltaTime  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
set 접근자 - [private](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/private) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

현재 스케일되지 않은 델타타임


### fpsUnscaledDeltaTime  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
set 접근자 - [private](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/private) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

현재 스케일되지 않은 FPS 델타타임


### fixedDeltaTime  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
set 접근자 - [private](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/private) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

현재 고정 델타타임


### dataPath  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [String](https://docs.microsoft.com/ko-kr/dotnet/api/System.String?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

[Application.dataPath](https://docs.unity3d.com/ScriptReference/Application-dataPath.html)


### streamingAssetsPath  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [String](https://docs.microsoft.com/ko-kr/dotnet/api/System.String?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

[Application.streamingAssetsPath](https://docs.unity3d.com/ScriptReference/Application-streamingAssetsPath.html)


### persistentDataPath  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [String](https://docs.microsoft.com/ko-kr/dotnet/api/System.String?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

[Application.persistentDataPath](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html)


### temporaryCachePath  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [String](https://docs.microsoft.com/ko-kr/dotnet/api/System.String?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

[Application.temporaryCachePath](https://docs.unity3d.com/ScriptReference/Application-temporaryCachePath.html)


### saveDataPath  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [String](https://docs.microsoft.com/ko-kr/dotnet/api/System.String?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

[Kernel.persistentDataPath](https://github.com/SimsimhanChobo/SC-KRM/wiki/SCKRM.Kernel#persistentdatapath) + "/Save Data"


### resourcePackPath  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [String](https://docs.microsoft.com/ko-kr/dotnet/api/System.String?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

[Kernel.persistentDataPath](https://github.com/SimsimhanChobo/SC-KRM/wiki/SCKRM.Kernel#persistentdatapath) + "/Resource Pack"


### projectSettingPath  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [String](https://docs.microsoft.com/ko-kr/dotnet/api/System.String?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

[Kernel.streamingAssetsPath](https://github.com/SimsimhanChobo/SC-KRM/wiki/SCKRM.Kernel#streamingAssetsPath) + "/projectSettings"


### companyName  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [String](https://docs.microsoft.com/ko-kr/dotnet/api/System.String?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

[Application.companyName](https://docs.unity3d.com/ScriptReference/Application-companyName.html)


### productName  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [String](https://docs.microsoft.com/ko-kr/dotnet/api/System.String?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

[Application.productName](https://docs.unity3d.com/ScriptReference/Application-productName.html)


### version  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [String](https://docs.microsoft.com/ko-kr/dotnet/api/System.String?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

[Application.version](https://docs.unity3d.com/ScriptReference/Application-version.html)


### unityVersion  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [String](https://docs.microsoft.com/ko-kr/dotnet/api/System.String?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

[Application.unityVersion](https://docs.unity3d.com/ScriptReference/Application-unityVersion.html)


### platform  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [RuntimePlatform](https://docs.unity3d.com/ScriptReference/RuntimePlatform.html)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

[Application.platform](https://docs.unity3d.com/ScriptReference/Application-platform.html)


### internetReachability  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [NetworkReachability](https://docs.unity3d.com/ScriptReference/NetworkReachability.html)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
set 접근자 - [private](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/private) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

[Application.internetReachability](https://docs.unity3d.com/ScriptReference/Application-internetReachability.html)


### gameSpeed  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
set 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

게임의 전체 속도를 결정 합니다


### isEditor  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

Editor: [ThreadManager.isMainThread](https://github.com/SimsimhanChobo/SC-KRM/wiki/SCKRM.Threads.ThreadManager#ismainthread) && [Application.isEditor](https://docs.unity3d.com/ScriptReference/Application-isEditor.html)  
Build: const false


### isPlaying  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

Editor: ![ThreadManager.isMainThread](https://github.com/SimsimhanChobo/SC-KRM/wiki/SCKRM.Threads.ThreadManager#ismainthread) || [Application.isPlaying](https://docs.unity3d.com/ScriptReference/Application-isPlaying.html)  
Build: const true


### isPlayingAndNotPaused  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Boolean](https://docs.microsoft.com/ko-kr/dotnet/api/System.Boolean?view=netframework-4.8)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

Editor: ![ThreadManager.isMainThread](https://github.com/SimsimhanChobo/SC-KRM/wiki/SCKRM.Threads.ThreadManager#ismainthread) || ([Application.isPlaying](https://docs.unity3d.com/ScriptReference/Application-isPlaying.html) && ![UnityEditor.EditorApplication.isPaused](https://docs.unity3d.com/ScriptReference/EditorApplication-isPaused.html))  
Build: const true


### emptyTransform  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Transform](https://docs.unity3d.com/ScriptReference/Transform.html)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

빈 게임 오브젝트


### emptyRectTransform  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [RectTransform](https://docs.unity3d.com/ScriptReference/RectTransform.html)  
get 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

사각 트랜스폼이 추가된 빈 게임 오브젝트



## 필드
### fps60second  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [const](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/const)  
타입 - [Single](https://docs.microsoft.com/ko-kr/dotnet/api/System.Single?view=netframework-4.8)  

1 / 60


### streamingAssetsFolderName  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [const](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/const)  
타입 - [String](https://docs.microsoft.com/ko-kr/dotnet/api/System.String?view=netframework-4.8)  

설명 없음



## 이벤트
### shutdownEvent  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Func\<Boolean\>](https://docs.microsoft.com/ko-kr/dotnet/api/System.Func-1?view=netframework-4.8)  
add 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
remove 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

프로그램 종료 이벤트


### allRefreshStart  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Action](https://docs.microsoft.com/ko-kr/dotnet/api/System.Action?view=netframework-4.8)  
add 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
remove 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

전체 새로고침 시작 이벤트


### allRefreshEnd  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
타입 - [Action](https://docs.microsoft.com/ko-kr/dotnet/api/System.Action?view=netframework-4.8)  
add 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
remove 접근자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  

전체 새로고침 끝 이벤트

## 메소드
### AllRefresh  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - UniTaskVoid  

전체 새로고침


### RevealInFinder  
엑세스 한정자 - [public](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/public) [static](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/keywords/static)  
반환 타입 - [Void](https://docs.microsoft.com/ko-kr/dotnet/api/System.Void?view=netframework-4.8)  

파일 탐색기로 열기

