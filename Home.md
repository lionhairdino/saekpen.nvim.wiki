# 색펜 Saekpen
네오빔의 extmark 하이라이트 기능을 활용하여, 형광펜과 비슷한 동작을 구현했습니다.
![saekpen](https://github.com/lionhairdino/saekpen.nvim/assets/61452610/c6fc016a-9c00-46ef-b1ae-84214b819018)

비슷한 기능의 다른 플러그인들과 차이
- 처음 사용할 때 별다른 설명 없이도 바로 쓸 수 있을 정도로 직관적입니다.
- Undo, Redo 기능이 있습니다.
- 편집 결과를 ANSI Escape Code 방식으로 변환하여 클립보드에 넣어 놓을 수 있습니다. (디스코드에 붙여 넣기 가능)

![saekpen_8pen](https://github.com/lionhairdino/saekpen.nvim/assets/61452610/f5d53eeb-428b-4a28-8317-396f5be6fa70)\
위와 같은 편집 결과를 `Y`로 클립보드에 복사한 후 디스코드에서 붙여 넣기 하면 아래 결과를 얻습니다.
![saekpen_discord](https://github.com/lionhairdino/saekpen.nvim/assets/61452610/aedaa8fb-4642-4b17-86d0-c1cef67a7c1c)\
디스코드의 ANSI 배경색 지원이 스펙에서 제시하는 색과 차이가 있어 위와 같이 변환하도록 만들었습니다.

- 별도의 파일을 이용하지 않고, 데이터를 출력하도록 만들어 유연성을 높였습니다.
![saekpen_data](https://github.com/lionhairdino/saekpen.nvim/assets/61452610/257aee8b-a818-4498-aea2-152490dbee69)


