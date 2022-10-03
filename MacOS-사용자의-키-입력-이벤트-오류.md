### 증상
![image](https://user-images.githubusercontent.com/44804024/193398970-0447bc2d-d766-45e4-b33b-81eb90189d82.png)
- MacOS에서 한글 입력 시 뒤의 한 글자가 추가되어 입력되는 이슈 확인되었습니다. 'Enter', 'Tab'을 통해 해시태그 입력받는데 'Enter'에서만 이슈가 발생하는 것으로 증상 확인되었습니다.

### 원인
- 구글링을 통해서 정확하지는 않지만 비슷한 사례들을 통해 MacOS에서 한글 키 입력을 처리하는 방식이 다름을 확인하였습니다.

### 해결 방안
- 검색을 통해서 onKeyPress를 통한 해결 방안이 보편적인 것으로 확인되었지만, 현재는 deprecated되어 다른 방법을 찾기로 했습니다.
- 'Enter' 입력 시 전체 단어와 마지막 음절 입력이 거의 동시에 순차적으로 일어난다고 생각해 debounce를 적용하여 지정한 시간 내의 마지막 이벤트만 처리하는 것으로 코드를 개선해 보았습니다.
- 처음 debounce를 적용했을 때는 시간 값을 1000ms로 했으나, 'Enter' 키 입력 후하단 tag 박스에 렌더링 되는 시간이 많이 길었습니다. 위 이슈가 거의 동시에 발생한다는 가정 후 10ms로 설정하였고, 해시태그 키 입력에는 거의 딜레이가 없어졌으며, MacOS에서도 한글 입력 시 정상적으로 동작하는 걸 확인하였습니다.

```javascript
const addTag = useCallback(
    debounce((event) => {
      if (event.key === 'Enter') {
        event.preventDefault();
        if (event.target.value.length > 0) {
          if (
            values.tags.findIndex((tag) => tag === event.target.value) === -1
          ) {
            const newTag = event.target.value;
            setValues((prev) => {
              return { ...prev, tags: [...prev.tags, newTag] };
            });
            event.target.value = '';
          } else {
            warning(`중복되는 태그입니다.`);
          }
        }
      }

      if (event.key === 'Tab') {
        event.preventDefault();
        if (event.target.value.length > 0) {
          if (
            values.tags.findIndex((tag) => tag === event.target.value) === -1
          ) {
            const newTag = event.target.value;
            setValues((prev) => {
              return { ...prev, tags: [...prev.tags, newTag] };
            });
            event.target.value = '';
          } else {
            warning(`중복되는 태그입니다.`);
          }
        }
      }
    }, 10), // 0.01s로 설정
    [values.tags]
  );
```