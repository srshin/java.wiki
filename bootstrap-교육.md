2019. 02.23
개발환경 : visual studio code 
https://fontawesome.com/start
http://sypbootstrap.dothome.co.kr/
ctrl-k ctrl-f 자동정렬
row : padding삭제 disply flex속성 사용(한 줄안에 요소들이 좌측으로 붙게 됨) 
비주얼 스튜디오 코드에서 한 줄 지우기 단축키
Ctrl + Shift + K
https://drive.google.com/drive/folders/1rPyiGloTvG8g-A3ki4fWSmwmx__SJcbp


``
<html lang="ko">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>안녕하세요. title입니다</title>
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css"
        integrity="sha384-ggOyR0iXCbMQv3Xipma34MD+dH/1fQ784/j6cY/iJTQUOhcWr7x9JvoRxT2MZw1T" crossorigin="anonymous">
    <script src="https://code.jquery.com/jquery-3.3.1.slim.min.js"
        integrity="sha384-q8i/X+965DzO0rT7abK41JStQIAqVgRVzpbzo5smXKp4YfRvH+8abtTE1Pi6jizo"
        crossorigin="anonymous"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.7/umd/popper.min.js"
        integrity="sha384-UO2eT0CpHqdSJQ6hJty5KVphtPhzWj9WO1clHTMGa3JDZwrnQq4sF86dIHNDz0W1"
        crossorigin="anonymous"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/js/bootstrap.min.js"
        integrity="sha384-JjSmVgyd0p3pXB1rRibZUAYoIIy6OrQ6VrjIEaFf/nJGzIxFDsf4x0xIM+B07jRM"
        crossorigin="anonymous"></script>
    <link rel="stylesheet" type="text/css" href="_bootstrap_실습1/css/main.css">
    <link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.7.2/css/all.css"
        integrity="sha384-fnmOCqbTlWIlj8LyTjo7mOUStjsKC4pOpQbqyi7RrhN7udi9RwhKkMHpvLbHG9Sr" crossorigin="anonymous">

</head>

<body>
    <h1 class="separator" id="container">Carousel</h1>
    <div class="container-fluid">
        <div class="row">
            <div id="myCarousel" class="carousel slide" data-ride="carousel">
                <ul class="carousel-indicators">
                    <li data-target="#myCarousel" data-slide-to="0" class="active"></li>
                    <li data-target="#myCarousel" data-slide-to="1"></li>
                    <li data-target="#myCarousel" data-slide-to="2"></li>
                </ul>
                <div class="carousel-inner">
                    <div class="carousel-item active">
                        <img src="_bootstrap_실습1/img/cat_carousel.jpg" class="w-100" alt="cat">
                        <div class="carousel-caption">
                            <h1>고양이 </h1>
                            <p>새침한 고양이</p>
                        </div>
                    </div>
                    <div class="carousel-item">
                        <img src="_bootstrap_실습1/img/dog_carousel.jpg" class="w-100" alt="dog">
                        <div class="carousel-caption">
                            <h1>강아지</h1>
                            <p>귀여운 강아지</p>
                        </div>
                    </div>
                    <div class="carousel-item">
                        <img src="_bootstrap_실습1/img/dog_cat_carousel.jpg" class="w-100" alt="dog_cat">
                        <div class="carousel-caption">
                            <h1>고양이와 강아지</h1>
                            <p>고양이와 강아지는 친구입니다</p>
                        </div>
                    </div>
                </div>
                <a href="#myCarousel" class="carousel-control-prev" data-slide="prev">
                    <span class="carousel-control-prev-icon"></span>
                </a>            
                <a href="#myCarousel" class="carousel-control-next" data-slide="next">
                    <span class="carousel-control-next-icon"></span>
                </a>            
    
            </div>

        </div>
    </div>

    <h1 class="separator" id="container">Container</h1>
    <div class="container red text-center">
        <h1>내가 만드는 첫번째 부트스트랩 페이지</h1>
        <h2>container</h2>
        <p>최대너비 1170px</p>
    </div>
    <div class="container-fluid yellow text-center">
        <h1>내가 만드는 첫번째 부트스트랩 페이지</h1>
        <h2>container-fluid</h2>
        <p>브라우저 사이즈에 맞게 유동적으로 너비 변화</p>
    </div>
    <h1 class="separator" id="grid_system"></h1>
    <div class="container">
        <div class="row">
            <div class="col-md-6 red">
                <h1>col-md-6</h1>
                <p>col-md-6</p>
            </div>
            <div class="col-md-6 red"></div>
        </div>
        <div class="row">
            <div class="col-md-4 yellow">
                <h1>col-md-4</h1>
            </div>
            <div class="col-md-4 yellow">
                <h1>col-md-4</h1>
            </div>
            <div class="col-md-4 yellow">
                <h1>col-md-4</h1>
            </div>
        </div>
        <div class="row">
            <div class="col-md-6 red">
                <h1>col-md-6</h1>
            </div>
            <div class="col-md-2 yellow">
                <p>col-md-2</p>
            </div>
            <div class="col-md-4 blue">
                <h1>col-md-4</h1>
            </div>
        </div>
    </div>
    <h1 class="separator" id="input">input</h1>
    <div class="container">
        <div class="form-group">
            <label for="usr">ID:</label>
            <input type="text" class="form-control" id="usr">
        </div>
        <div class="form-group">
            <label for="pw">비밀번호:</label>
            <input type="password" class="form-control" id="pw">
        </div>
        <div class="form-group">
            <label for="txtarea">글쓰기</label>
            <textarea name="" id="txtarea" cols="30" rows="10" class="form-control"></textarea>
        </div>
        <h3>세로 checkbox</h3>
        <div class="form-check">
            <input type="checkbox" id="check1" class="form-check-input">
            <label for="check1">option1</label>
        </div>
        <div class="form-check">
            <input type="checkbox" id="check2" class="form-check-input">
            <label for="check2">option2</label>
        </div>
        <div class="form-check">
            <input type="checkbox" id="check3" class="form-check-input">
            <label for="check3">option3</label>
        </div>
        <h3>세로 radiobutton</h3>
        <div class="radio">
            <input type="radio" id="radio1" name="optradio" value="1" class="form-check-input" checked>
            <label for="radio1">option1</label>
        </div>
        <div class="radio">
            <input type="radio" id="radio2" name="optradio" value="2" class="form-check-input">
            <label for="radio2">option2</label>
        </div>
        <div class="radio">
            <input type="radio" id="radio3" name="optradio" value="3" class="form-check-input">
            <label for="radio3">option3</label>
        </div>
        <div class="container">
            <form action="">
                <div class="input-group">
                    <div class="input-group-prepend">
                        <span class="input-group-text">
                            <i class="far fa-envelope-open"></i>
                        </span>
                    </div>
                    <input type="text" id="email" class="form-control form-control-lg" placeholder="Email">
                </div>
                <div class="input-group">
                    <input type="password" id="password" class="form-control form-control-lg" placeholder="Password">
                    <div class="input-group-append">
                        <span class="input-group-text">
                            <i class="fas fa-key"></i>
                        </span>
                    </div>
                </div>
            </form>
        </div>

    </div>


    <h1 class="separator">img</h1>
    <div class="container">
        <div class="row">
            <div class="col-md-4">
                <h1>img-fluid</h1>
                <img src="_bootstrap_실습1/img/dog.jpg" class="img-fluid" alt="dog">
            </div>
            <div class="col-md-4">
                <h1>img-rounded</h1>
                <img src="_bootstrap_실습1/img/dog_cat.jpg" class="img-fluid rounded" alt="dog_cat">
            </div>
            <div class="col-md-4">
                <h1>rounded-circle</h1>
                <img src="_bootstrap_실습1/img/cat.jpg" alt="" class="rounded-circle img-fluid ">
            </div>
        </div>
    </div>
    <h1 class="separator" id="table">table</h1>

    <div class="container">
        <table class="table">
            <thead>
                <th>이름</th>
                <th>전화번호</th>
                <th>메일</th>
            </thead>
            <tbody>
                <tr>
                    <td>김수영</td>
                    <td>010-027-1027</td>
                    <td>kim@naver.com</td>
                </tr>
                <tr>
                    <td>sloen</td>
                    <td>039-208-382</td>
                    <td>slon@ndjsd.com</td>
                </tr>
                <tr>
                    <td>김수임</td>
                    <td>093-2028</td>
                    <td>kim@lkjsf</td>
                </tr>
            </tbody>
        </table>
    </div>
    <div class="container">
        <table class="table table-hover">
            <thead>
                <th>이름</th>
                <th>전화번호</th>
                <th>메일</th>
            </thead>
            <tbody>
                <tr>
                    <td>김수영</td>
                    <td>010-027-1027</td>
                    <td>kim@naver.com</td>
                </tr>
                <tr>
                    <td>sloen</td>
                    <td>039-208-382</td>
                    <td>slon@ndjsd.com</td>
                </tr>
                <tr>
                    <td>김수임</td>
                    <td>093-2028</td>
                    <td>kim@lkjsf</td>
                </tr>
            </tbody>
        </table>
    </div>


    <div class="container">
        <table class="table table-striped">
            <thead>
                <th>이름</th>
                <th>전화번호</th>
                <th>메일</th>
            </thead>
            <tbody>
                <tr>
                    <td>김수영</td>
                    <td>010-027-1027</td>
                    <td>kim@naver.com</td>
                </tr>
                <tr>
                    <td>sloen</td>
                    <td>039-208-382</td>
                    <td>slon@ndjsd.com</td>
                </tr>
                <tr>
                    <td>김수임</td>
                    <td>093-2028</td>
                    <td>kim@lkjsf</td>
                </tr>
            </tbody>
        </table>
    </div>


    <h1 class="separator">button</h1>
    <div class="container">
        <button class="btn btn-primary">primary</button>
        <button class="btn btn-success">Success</button>
        <button class="btn btn-info">info</button>
        <button class="btn btn-warning">warning</button>
        <button class="btn btn-danger">danger</button>
        <button class="btn btn-light">light</button>
        <button class="btn btn-secondary">secondary</button>
        <button class="btn btn-dark">dark</button>
        <button class="btn btn-link">link</button>
    </div>

    <div class="container">
        <h3></h3>
        <a href="#" class="btn btn-primary">a 태그버튼</a>
        <input type="button" class="btn btn-primary" value="input button">
        <input type="submit" class="btn btn-success" value="Submit butten">
        <input type="reset" class="btn btn-success" value="Submit butten">

    </div>
    <div class="container">
        <h3>grid system을 사용한 버튼 배치</h3>
        <div class="row">
            <div class="col">
                <button class="btn btn-primary btn-block">확인</button>
            </div>
            <div class="col">
                <button class="btn btn-danger btn-block">취소</button>
            </div>
            <button class="btn btn-danger btn-block">btn-block</button>
        </div>
    </div>
    <div class="container">
        <h3>btn-group-vertical</h3>
        <div class="row">
            <div class="btn-group">
                <button class="btn btn-dark">고양이</button>
                <button class="btn btn-secondary">강아지</button>
                <button class="btn btn-light">비둘기</button>
            </div>
        </div>
    </div>

    <div class="container">
        <h3>btn-group-vertical</h3>
        <div class="row">
            <div class="btn-group-vertical">
                <button class="btn btn-dark">고양이</button>
                <button class="btn btn-secondary">강아지</button>
                <button class="btn btn-light">비둘기</button>
            </div>
        </div>
    </div>
    <!-- navigation-->
    <h1 class="separator">navigation</h1>
    <nav class="navbar navbar-expand-sm bg-primary navbar-dark">
        <div class="container">
            <a href="http://playdata.io" class="navbar-brand">
                <img src="_bootstrap_실습1/img/play_data_white.png" alt="playdata">
            </a>
            <div class="collapse navbar-collapse justify-content-end" id="collapsibleNavbar">
                <ui class="nav navbar-nav">
                    <li class="nav-item active"><a href="" class="nav-link">Main</a></li>
                    <li class="nav-item"><a href="#container" class="nav-link">Container</a></li>
                    <li class="nav-item"><a href="" class="nav-link">Grid system</a></li>
                    <li class="nav-item"><a href="#table" class="nav-link">Table</a></li>
                    <li class="nav-item"><a href="" class="nav-link">Img</a></li>
                    <li class="nav-item"><a href="" class="nav-link">Navigation</a></li>
                    <li class="nav-item"><a href="" class="nav-link">Carousel</a></li>
                    <li class="nav-item"><a href="" class="nav-link">Modal</a></li>
                    <li class="nav-item"><a href="" class="nav-link">Btn</a></li>
                </ui>
            </div>
        </div>
    </nav>
    <nav class="navbar navbar-expand-sm bg-dark navbar-dark">
        <div class="container">
            <a href="http://playdata.io" class="navbar-brand">
                <img src="_bootstrap_실습1/img/play_data_white.png" alt="playdata">
            </a>
            <!-- 햄버거 버튼 -->
            <button class="navbar-toggler" data-toggle="collapse" data-target="#myNavbar">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse justify-content-end" id="myNavbar">
                <ul class="nav navbar-nav">
                    <li class="nav-item"><a href="" class="nav-link">게시판</a></li>
                    <li class="nav-item"><a href="" class="nav-link">갤러리</a></li>
                    <li class="nav-item"><a href="" class="nav-link">로그인</a></li>
                </ul>

            </div>


        </div>
    </nav>


</body>

</html>

``