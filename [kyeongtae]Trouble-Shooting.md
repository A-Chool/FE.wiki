### 1) 소설 로그인시 크롬브라우저에서만 토큰이 쿠키에 들어가지 않는 현상
→ 상황 : 유저가 소셜로그인을 했을 경우 사파리나 파이어 폭스 브라우저에서는 정상적으로 토큰이 쿠키에 저장이 되었으나 크롬 브라우저에서는 저장이 되지않음 

→ 해결 : 쿠키에 토큰을 넣는 로직 부분에서 path의 값이 지정되지 않음으로 인해 웹어플리케이션의 모든 URL 범위에서 전송이 가능하도록 path = / 로 값을 변경

    const setCookie = (Authorization, value, exp = 5) => {
      let date = new Date();
      date.setTime(date.getTime() + exp * 24 * 60 * 60 * 1000);
      document.cookie = `${Authorization}=${value}; expires=${date.toUTCString()}; path=/;`;
    }; 

***

### 2) 새로고침시 체크인 페이지에서 타이머의 값이 NAN으로 나오는 현상
→ 상황 : useEffect로 서버에서 값을 받아온후 타이머에 돌려주는대 랜더링 순서로 인해서 값이 들어오기전 출력하여 타이머의 값이 NAN으로 인식되고 이에 따라 타이머가 작동하지 않음

→ 해결 : 의존성 배열을 사용하여 해당하는 값이 들어올고나서 타이머에 값이 입력되게 변경

  const lastLog = logs?.length === 0 ? logs?.[logs?.length-1] : logs?.[logs?.length-1].checkOut

    React.useEffect(() => {
      if (lastLog === null){
        setIsActive(true);
        setIsPaused(!isPaused);
      } else {
        setIsActive(false);
        setIsPaused(true);
      }
    }, [lastLog]);  

***

### 3) AWS Amplify로 배포후 소셜로그인이 되지 않는 현상
→ 상황 : AWS Amplify로 배포후 유저가 소셜로그인을 했을 경우 REDIRECT_URI로 요청을 보내 값을 받아오지만 로그인이 되지 않는 상황

→ 해결 : AWS Amplify console 에 환경변수를 설정해주어서 해결하였음

***

### 4) 통계페이지 첫 진입시 로딩이 되지 않는 현상
→ 상황 : 통계페이지 첫 진입시 그래프에 들어가야 하는 값이 undefined가 뜨며 map 함수가 작동하지 않아서 오류가 나오는 상황

→ 해결 : rank 모듈의 initialState에 초기값에 빈 배열을 넣어서 해결하였음

    const initialState = {
      rank : [],
      carrot : [
        {
          day: '2022-01-01', 
          value: 0
        },
        {
          day: '2022-01-02', 
          value: 1
        },
      ],
      line : {
          usersAvg:[],
          myTotal:[]
        }
    }

→ 지금까진 운좋게 이런일이 없어서 initialState의 중요성을 모르고있었는대 해당 문제를 2일동안 삽질하면서 중요성을 마음깊이 알게되었다....

***

### 5) textarea에서 엔터가 입력된 글이 div에선 줄바꿈이 되지 않는 문제
→ 상황 : textarea에서 엔터로 줄바꿈을 입력하고 저장했을 경우 \n 이 입력되어서 줄바꿈이 되어야 하지만 되지않는 상황

→ 해결 : react에선 \n 을 인식하지 못해 생기는 문제였고 서버에서 받아온 데이터를 \n 을 기준으로 쪼개서 입력해주는 방법으로 해결

    const split = groundRule?.split("\n").map((line) => {
      return (
        <span>
            {line}
          <br />
        </span>
      );
    })

***
