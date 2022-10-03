### 증상
<img width="821" alt="스크린샷 2022-10-03 오후 2 36 17" src="https://user-images.githubusercontent.com/108949232/193507947-7e3253da-5cd3-4e1f-b893-b71b179ae292.png">


- 랜덤 기능을 활성화 시켰을때 랜덤으로 재생시켜야하는 곡이랑 현재 재생하고 있는 같은곡이 걸렷을경우 노래가 재생이 안되고 멈춰버리는 오류가 발생했습니다.

### 원인
- PlayList에 있는 곡을 랜덤으로 뽑힌 곡이랑 지금 재생중인 곡이랑 겹쳐서 끝난곡 으로 인식되는걸 확인했습니다. 

### 해결 방안
- 검색을 통해 Math.random()를 사용하면 중복되는index 있다는걸 확인했습니다.
- 지금 재생중인 곡이랑 random을 시행 했을 경우 다르면 그대로 실행 같을 경우 filter메소드를 사용하여 지금 재생중인 곡을 제외 시키고 그 사이에서 랜덤을 돌리는 함수를 만들었습니다. 
- 랜덤 플레이가 됐지만 실행 시키면 재생이 안되고 멈춰버리는 이슈가 발생했습니다.
- Audio 객체를 검색하여 audio 상태가 재생할수 있는 상태가 되면 실행 시켜주는 autoplay 있어서 랜덤 곡이 재생 될때 currentTime을 0으로 만들어 주어 재생 시킬수있는 상태로 만들어 autoplay를 실행시켜 주었습니다.

#### 랜덤 함수
```javascript
const randomHandle = () => {
    const random = Math.floor(Math.random() * playList.length);
    if (playList[random].postId !== currentSong.postId) {
      setCurrentSong(playList[random]);
      audioRef.current.currentTime = 0;
      setIsAutoplay(true);
    } else {
      const filterRandom = playList.filter(
        (x) => x.postId !== currentSong.postId
      );
      const retryRandom = Math.floor(Math.random() * filterRandom.length);
      setCurrentSong(filterRandom[retryRandom]);
      audioRef.current.currentTime = 0;
      setIsAutoplay(true);
    }
  };

  const randomHandleMember = () => {
    if (playListMemberIsLoaded) {
      const random = Math.floor(Math.random() * playListMember.length);
      if (playListMember[random].postId !== currentSongMember.postId) {
        setCurrentSongMember(playListMember[random]);
        audioRef.current.currentTime = 0;
        setIsAutoplay(true);
      } else {
        const filterRandom = playListMember.filter(
          (x) => x.postId !== playListMember[random].postId
        );
        const retryRandom = Math.floor(Math.random() * filterRandom.length);
        setCurrentSongMember(filterRandom[retryRandom]);
        audioRef.current.currentTime = 0;
        setIsAutoplay(true);
      }
    }
  };
```
#### 함수 쓰이는 곳

```javascript
useEffect(() => {
    if (getCookie('authorization') !== undefined) {
      if (playListMemberIsLoaded) {
        const audioEnd = audioRef.current.ended;

        if (audioEnd) {
          if (isRandom) {
            randomHandleMember();
          } else {
            skipNext();
          }
        }
      }
    } else {
      const audioEnd = audioRef.current.ended;
      if (audioEnd) {
        if (isRandom) {
          randomHandle();
        } else {
          skipNext();
        }
      }
    }
  }, [
    percentage,
    isRandom,
    playing,
    playListMemberIsLoaded,
    playListMember,
    playList,
  ]);
```