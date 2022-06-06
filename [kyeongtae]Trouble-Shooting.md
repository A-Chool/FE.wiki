### 1) 소설 로그인시 크롬브라우저에서만 토큰이 쿠키에 들어가지 않는 현상
→ 상황 : 유저가 소셜로그인을 했을 경우 사파리나 파이어 폭스 브라우저에서는 정상적으로 토큰이 쿠키에 저장이 되었으나 크롬 브라우저에서는 저장이 되지않음 

→ 해결 : 쿠키에 토큰을 넣는 로직 부분에서 path의 값이 지정되지 않음으로 인해 웹어플리케이션의 모든 URL 범위에서 전송이 가능하도록 path = / 로 값을 변경
    const setCookie = (Authorization, value, exp = 5) => {
      let date = new Date();
      date.setTime(date.getTime() + exp * 24 * 60 * 60 * 1000);
      document.cookie = `${Authorization}=${value}; expires=${date.toUTCString()}; path=/;`;
    };
<br>
<br>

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
<br>
<br>

