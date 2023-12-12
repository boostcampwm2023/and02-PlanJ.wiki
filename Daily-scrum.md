# 1일차 데일리 스크럼

<p>주제 선정<p>
<p>개인 Todo 리스트<p>
<hr>
<ul>
<li>매일 할 일들을 적어 할 일을 체크하는데 매일 또는 일정 주기마다 진행하는 일을 자동으로 추가해줘 사용자에게 편리함을  가져다 줄 수 있게 합니다.</li>
<li>기존 사용 하던 개인 투 두 리스트 개선하고 싶은 점
<ul>
<li>달력으로 볼 수  없다는 점, 할 일이 끝나는 시점이 매일 자정인 점, 매주 반복을 해당 요일만 가능하다는 점</li>
</ul>
</li>
</ul>
<p>추가 사항</p>
<hr>
<ul>
<li>todo list에 다른 사용자 초대, 공동 작업</li>
<li>달력을 출력하여 매일 어떤 일을 완료했는지, 어떤 일들이 남았는지 볼 수 있게 화면에 출력</li>
<li>각 할 일들의 종료되는 시점(날짜, 시간)에 따라 일들의 기한이 자동으로 끝나는 기능</li>
<li>할 일이 종료되면 날짜 별 혹은 행동 별로 한 줄 피드백을 남기는 기능</li>
<li>할 일들이 일정 주기마다 다시 해야한다면 자동으로 추가해주며, 해당 정보는 이전에 설정해둔 정보(마감 시점, 일의 정보)와 같게 추가가됩니다.</li>
<li>할 일을 완료하면 포인트를 올려 식물 키우는 것처럼 성취감을 만족 시키는 기능</li>
<li>카테고리 구분 및 추가해서 한 눈에 보기</li>
<li>할 일들에게 알람을 추가해줍니다. 해당 알람기능은 종료되는 시점을 기준으로 5분전 10분전 등 알람을 알려주거나, 시간을 따로 정해서 알람을 줄 수 있습니다.(해당 알람은 앱알람으로 생각하되 벨소리나 시스템알람을 이용)</li>
<li>공부 등을 위해 방해 금지 모드를 설정 할 수 있는 기능</li>
<li>네이버 AI 음성인식을 통해 자동으로 Todo 리스트 추가하기</li>
<li>위치 정보 가져오기 기능</li>
</ul>
<hr>
<p>깃 레파지토리 생성<p>
<ul>
<li><a href="https://github.com/boostcampwm2023/and02-MyTodoList">https://github.com/boostcampwm2023/and02-MyTodoList</a></li>
</ul>
<p>그라운드 룰<p>
<ul>
<li>
<p>오프라인 - 화, 목 필수 / 월,수 자유</p>
</li>
<li>
<p>지각생 음료 사기</p>
<ul>
<li>지각할 것 같으면 팀원들에게 미리 말하기</li>
</ul>
</li>
<li>
<p>커밋 전 리포맷</p>
</li>
<li>
<p>커밋메시지 헤더 ( 첫 글자 대문자+ 콜론)</p>
</li>
<li>
<p>예시 : Feat: 제목1</p>
</li>
</ul>
<p>
<img src="https://github.com/boostcampwm2023/and02-MyTodoList/assets/56026214/d1d7e9de-afc0-4614-9a27-d45088077f23"/>
</p>
<ul>
<li>PR시 각 분야(안드로이드, 백엔드) 팀원이 함께 확인 후 머지하기</li>
<li>팀 내 역할</li>
</ul>


이름 | 역할
-- | --
윤찬 | 앱 개발
최지웅 | 앱 개발
신유빈 | 앱 개발
하준수 | 백엔드 개발
김지영 | 백엔드 개발


<p>협업 방식 브랜치 정하기<p>
<ul>
<li>메인 - dev</li>
<li>안드로이드 - And</li>
<li>백엔드  - Be</li>
</ul>
<!-- notionvc: 8fb96388-bc4f-414c-ad18-d1e7054f853f -->



# 2일차 데일리 스크럼

---


1. 11/7일 데일리 스크럼
 - 오늘 하루 화요일은 11시에 오프라인을 갖게 되어, 10시에 진행하는 데일리 스크럼을 진행하지 않고 만남을 먼저 갖게 되었다.
 - 오프라인 모임을 통해 좀 더 자유로운 아이스 브레이킹을 진행하여 좀 더 친해지는 과정을 진행했다.
 - 모여서 주제에 대한 구분을 팀원들과에 얘기를 통해 좀 더 윤곽을 잡는 과정을 데일리 스크럼 대체로 진행했다.


2. 기획서 작성

의견 내용

- 캘린더와 TodoList의 기능을 합치는 과정에서 의견을 주고받음
    - 두 개의 차이점을 설명하며 이를 하나로 방향으로 틀지, 두 가지 장점을 합쳐서 새로운 기능을 만들지 의견 공유
    - 캘린더와 todoList를 합치는 방향으로 진행
    - 하단바와 상단 앱바 구성에 대한 논의
        - 하단바 존재 여부 → 뷰페이저 사용하면 필요 없을 가능성 vs 시각적으로 보여주는 것이 좋다
    - 리스트 화면 → 할 일 목록들을 어떤 방식으로 보여줄 것인지 의논
        - 카테고리 별로 보여줄 것인지 기간 별로 보여줄 것인지
        - 중요도, 날짜, 카테고리를 선택해서 보여줄 수 있도록
    - 달력 화면 표시 데이터
        - 달력 화면에 날짜가 설정된 데이터만 표시할지 모든 일정을 표시할지 논의
        - 날짜 별로 어떠한 방식으로 일정이 있는지 표시할지 논의

3. 목업 스케치

- UI/UX 목업 작성
    - 간단한 목업 화면들을 구성했다.
        - 메인 화면(달력)
        - 카테고리 리스트 화면
        - 사용자 설정 화면
        - todo 목록 추가/변경 화면
        - 달력 상세 정보(달력 해당 날짜 클릭 시)
        - 반복 알람 설정 화면


# 3일차 데일리 스크럼

---


 - 오늘 상태 체크 
 - 계획 얘기하기
    - 테마 색상 정하기
    - 멘토 질문 작성
    - 기획서 작성
    - 프로토타입 작성

1. 멘토링 일지 사전질문 작성

- 멘토링 시간에 어떤 것을 질문하고 이야기를 나눌지 미리 회의함
    - 아젠다: 설계 및 기획
    - 데이터 흐름의 적절성
    - 기획서에 추가할 내용
    - 계획의 실현 가능성
    - 기술적 도전 과제의 적절성
        - 프론트 : 동기화, 애니메이션 적용해보기, 버전 카탈로그 사용해보기, Android JetPack 제대로 이해하고 사용하기, 네이버 지도 api 사용해보기
        - 백엔드: 쿼리 최적화, 지도 API, 인공지능 API, 도커/컨테이너를 이용한 배포, HTTPS 적용

2. 목업 스케치를 바탕으로 figma 프로토타입 제작

- 애플리케이션의 테마 색상을 토론으로 지정함



# 4일차 데일리 스크럼

---
+ 3일차 멘토님 피드백을 듣고 주제 방향성에 대해 다시 논의
    + 백엔드 다음주까지 스키마랑 오프라인 기능지원 범위, 기간 설정 정하기
    + 안드로이드는 너무 무난하다 아이디어에 엣지를 정해서 자신만의 기능을 추가하는 것이 좋아보인다.

+ 방향성 정하고, 포인트 기능을 생각해서 기획서 추가
+ 피그마 화면 구성하기
+ DB 구조 초안 설계 (ERD 작성)


# 6일차 데일리 스크럼

1. 데일리 스크럼

- 피그마, 백로그 작성한 것 확인

2. 이번주 계획

- 프로젝트 공통 부분 개발
- 화면 구현 계획
    - 로그인
    - 회원가입
    - 메인 화면 중 일정 볼 수 있는 화면 구현
- 추가 여유 있으면 일정 만드는 것까지 구현할 계획

3. 안드로이드

- 안드로이드 프로젝트 초기화 및 주요 라이브러리 적용
    - 버전 카탈로그를 통해 라이브러리 적용
    - hilt 적용
    - 주요 라이브러리 설정 (retrofit, room 등)
- 프로젝트 코드 관련 아이디 및 함수 컨벤션 관련 얘기

```xml
<!--
        어떤뷰속성_화면이름_어떤역할인지
        android:id="@+id/et_login_id"

        Button : btn
        TextView : tv
        EditTextView : et
        ImageView : iv
        ProgressBar : pb
        Layout : layout
        recyclerView : rv
        toolbar : tb
        FragmentContainerView : fragment_container
        nestedScrollView : nsv
        viewPager = vp
    -->
```

4. 백엔드

- 마스터 클래스 때 배운 VPC를 할 것인지?
- 반복 설정에 대한 DB 스키마 정의
    - 일정마다 데이터를 추가
    - 일정 하나에서 반복까지 관리

</aside>

# 7일차 데일리 스크럼


1. 데일리 스크럼

- Github Project 생성, 이슈 관리
    - 이번 주 관련된 이슈들을 생성
        - 로그인, 메인화면, 회원가입 부분 이슈 생성
- 라벨, 마일스톤, 이번주 관련된 이슈들을 생성 후 Github Project에 저장

2. 라벨 목록

- 안드로이드, 백엔드 구분
- 중요도 Could, Should, Must로 단계 분리
- 깃 컨벤션 라벨들을 사용

<img width="1227" alt="1" src="https://github.com/boostcampwm2023/and02-PlanJ/assets/56026214/44a14eae-7778-4784-b187-ea4eecad8bec">


3. 마일스톤

- 주요 기능들을 정리
- main - 주요 화면(일정들을 볼 수 있는 부분)
- signup - 회원가입
- login - 로그인
- widget - 위젯 관련
- setting - 설정 화면 전체
- category - 일정들을 카테고리별로 분류하는 부분 구현 관련
- alarm - 사용자 알람 부분 관련 기능들
- schedule - 사용자 일정관련 부분들 구현

<img width="508" alt="2" src="https://github.com/boostcampwm2023/and02-PlanJ/assets/56026214/521e2b22-7109-4c34-9f1d-38352bd8d770">



# 8일차 데일리 스크럼

1. 안드로이드
- 회원가입, 로그인 부분 network 연결 
- 이메일, 비밀번호 유효성 검사 기능 구현

2. 백엔드
- ncloud에서 Cloud DB for MySQL 서비스를 이용하여 DB용 서버를 생성함
- 개발 환경에서 DB 접속 정보를 환경변수를 이용하여 숨김
@nestjs/config의 ConfigService 또는 ConfigType을 이용하려 했으나 클래스 내부가 아닌 일반 객체에서 환경변수를 이용하는 경우이므로 적용하는 것이 적합하지 않다고 판단하였음. 그래서 그냥 process.env.NAME을 사용함



# 9일차 데일리 스크럼

__데일리 스크럼__

- 각자 PR 보낸 내용 설명
    - 메인 today화면 애니메이션 적용
    - 중복 코드가 많아서 중복 리사이클러뷰를 이용하여 코드 줄이기,.
- 진행 상황 공유
- 안드로이드 멘토 받은 내용 설명
- 추가 논의
- 오늘 할 일

# 11일차 데일리 스크럼

1. 3주차 계획

- 백엔드
    - 이번주까지 개인 일정에 대한 CRUD 지원
    - NCP에서 VPC 구성
    - DB 스키마 수정

- 안드로이드
    - 한국 시간으로 시간 계산
    - 개인 일정 앱 기능 구현까지 목표 ( + 알림)
    - 네이버 소셜 로그인 기능 구현
    - 검색, 설정 UI 구현

1. 안드로이드 역할 분담
 - ui 변경 및 일정 생성 다이얼로그 구현 - 윤찬
 - 일정 상세/편집 화면 구현 - 신유빈
 - 주간 일정 화면 구현 - 최지웅

# 12일차 데일리 스크럼

## 데일리 스크럼

- 안드로이드 백엔드 현황 공유
- 팀원 상태 보통

## 안드로이드 컨벤션 회의

- Dao, API → 어노테이선 + 리턴
- 레포지터리에서 가져오는 함수 이름 - ex)get작업명
- 프레그먼트 바인딩은 HomeFrgment에서 사용하는 방식으로 작성하기
- 전체적인 코드에서 함수의 선언이나 재정이의 위치는 재정의가 상단, 함수는 메인에서 호출하는 순서대로 작성
- 클릭이벤트 사용은 set(작동 이름)
- adapter를 추가할 경우 initAdapter, 이후 처리는 setAdapter
- ViewHolder와 분리
- “view종류”_”view파일 이름”_”역할”
    - ex) btn_dialog_kategorie_add
- `SerializedName` 를 붙이고 한줄로 작성하기
- 함수와 함수, 변수와 함수 사용, 클래스 선언후 변수나 함수를 사용할때,

### 예시)바인딩 선언

```kotlin
class SignInFragment : Fragment() {

    private lateinit var binding: FragmentSignInBinding
    private val viewModel: SignInViewModel by viewModels()

    override fun onCreateView(
        inflater: LayoutInflater, container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View {
        binding = FragmentSignInBinding.inflate(layoutInflater, container, false)
        binding.viewModel = viewModel
        binding.lifecycleOwner = viewLifecycleOwner

        return binding.root
    }
}
```

```kotlin
class HomeFragment : Fragment() {
    private var _binding: FragmentHomeBinding? = null
    private val binding get() = _binding!!

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View {
        _binding = FragmentHomeBinding.inflate(inflater, container, false)
        return binding.root
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        binding.vpMain.adapter = MyFragmentPagerAdapter(this)
    }
    
    override fun onDestroyView() {
        _binding = null
        super.onDestroyView()
    }
]
```

if문 규칙

```kotlin
// if-else 문이 짧다면?
// 1
if (today == now) {
   a = 0
} else {
   a = 1
}
```

- 어떤뷰속성_화면이름_어떤역할인지
- 만약 화면 이름이 SignUp 이런 식이라면? + 어떤 역할인지 쓸 때 띄어쓰기가 필요하다면?
    - tv_signUp_email
    - tv_signup_email
    - tv_sign_up_email ⭕
    
- RadioGroup → rg_dialog_alarm_역할

- BottomNavigationView → bnv_main_
- TextInputLayout → til_main_
- AutoCompleteTextView → actv_main_

---

하나만 존재하는 경우

“view종류”_”view위치”, Layout종류는 풀네임

- Toolbar → toolbar_main(toolbar_화면 이름)
- TabLayout → tab_layout_home
- ViewPager → view_pager_home

## 백엔드

- Type ORM
    - 날짜 쿼리
        - https://easy-coding.tistory.com/110
    - join
        - https://willnfate.tistory.com/entry/TypeORM-Relations
        - https://sjh9708.tistory.com/39

```tsx
const founds = await this.createQueryBuilder("schedule_metadata")
      .leftJoinAndSelect("schedule_metadata.children", "schedule")
      .andWhere("schedule_metadata.user_id = :userId", { userId: user.userId })
      .andWhere("schedule.endAt BETWEEN :todayStart AND :todayEnd ", { todayStart, todayEnd })
      .getMany();
```

```sql
SELECT schedule_metadata.*, schedule.*
FROM schedule_metadata
LEFT JOIN schedule ON schedule_metadata.id = schedule.schedule_metadata_id
WHERE schedule_metadata.user_id = :userId
AND schedule.endAt BETWEEN :todayStart AND :todayEnd;
```

`schedule_metadata` 테이블에서 `user_id`가 `:userId`인 레코드를 찾고, 해당 `schedule_metadata` 레코드의 `id`와 `schedule` 테이블의 `schedule_metadata_id`가 일치하는 레코드를 찾음. 그리고 `schedule.endAt`이 `:todayStart`와 `:todayEnd` 사이인 레코드만 선택


# 13일차 데일리 스크럼
## 백엔드

- Docker로 nginx 구동 시 권한 없음 문제
    - https://qiita.com/youngbird/items/b47e613dd2b8d4f90edc
- Docker 서버 띄우기
    - 
- Docker credential
    - https://iamjjanga.tistory.com/43
- Eager loading vs Lazy loading
    - [[https://velog.io/@kwaktaemin_/TypeORM-Eager-Loading-Lazy-Loading-및-N-1](https://velog.io/@kwaktaemin_/TypeORM-Eager-Loading-Lazy-Loading-%EB%B0%8F-N-1)](https://velog.io/@kwaktaemin_/TypeORM-Eager-Loading-Lazy-Loading-%EB%B0%8F-N-1)
    - https://seungtaek-overflow.tistory.com/9


# 14일차 데일리 스크럼
## 데일리 스크럼

- 지도 기능 시연 → wow!
- 각 팀 별 진행 상황 공유

- 백엔드 오늘 계획
    - 로그인 시 JWT 토큰 발행
    - 모든 기능 → 토큰 기준으로 Validation
    - 일정 수정 api에서 지도 정보(장소이름, 주소, 위도, 경도) 입력 및 db 저장 구현
    - 친구 목록에 대한 db 테이블 추가 및 로직 구현


# 16일차 데일리 스크럼
# 계획 및 회고 내용

- 상세에서 처음에 목록 보일 때만 된다.
- 토큰으로 전부 바뀌어서 일정 생성, 카테고리 생성도 토큰으로 바뀌었다.
- stomp, [[socket.io](http://socket.io/)](http://socket.io) , while문으로 1분마다 서버에 요청해서 데이터를 업데이한다.  (멘토님한테 물어보고 결정)
- 위치 설정을 어떻게 해야하나
    - 도착, 출발 지점을 만든다.
    - 지도를 받아온다.
    - 출발 지점지 null이면 일반 알림, 아니면 출발 시점 기준 알림

# 안드로이드 계획

- 소셜로그인
- 알림
- 위젯
- 위치 지정하면 자동으로 알림 받게 하는 것 → 걸리는 시간 백엔드에서 보내줌
- 네이버 캘린더 연동 (후순위)
- 리팩토링(중요!)
- 테스트 배포(파이어베이스)
- 설정 화면 기능 구현
    - 로그아웃
    - 회원탈퇴
    - 프로필수정 → 갤러리 연결 (후순위)

# 백엔드 계획

- 일정 관련된 것 마무리하기


# 17일차 데일리 스크럼
# 데일리 스크럼

- 각자 어제 진행했던 내용 공유
- 안드로이드
    - 도착 지점 기능 구현하기
        - 도착지와 출발지점을 정하면 해당 시간과 거리, 지도에서 갈 수 있는 거리를 보여준다.
        - 네이버 direction을 이용했는데 이게 지금 차량으로만 가능, 나중에 추후 대중교통이 나오면 적용할 예정이다.
    - 알람 매니저 기능 구현
        - 알람 매니저로 일정 알림 기능 구현했다.
        - 아직 적용은 안하고 테스트로 진행한 것을 보여준다.
    - 주간 화면 제장
        - 기능은 대부분 완료했다고 설명했따
    - 소셜 로그인
        - 네이버 소셜 로그인을 하기 위해 알아야 할 것이 있어, 배우는 중이라고 얘기했다.


# 18일차 데일리 스크럼
## 데일리 스크럼

- 서버 연결 시 발생한 문제
- 데이터 형식에 대한 이야기


# 19일차 데일리 스크럼

# 21일차 데일리 스크럼
# 데일리 스크럽

- 
- 이번 주 계획
    - api 연결하고 데이터 변경
    - 리팩토링
    - 일정 친구 추가하기
    - 위젯 만들기
    - 버그 고치기
    - 프로필 사진 유해성 검사
    - 홈(오늘/주간) 화면 구현
    

### 백엔드

- 그린아이 API 사용법
    - https://api.ncloud-docs.com/docs/ai-application-service-greeneye-custom-api
    

# 안드로이드

- 룸을 다시 제거하고 api 요청으로 연결하는 작업을 수행했다.
- 
1. 일정 -> 상세일정 연결하기/카테고리 가져오기 - 신유빈
2. 카테고리 이름을 통해서 categoryUuid 찾기 -
3. 다이얼로그에서 카테고리 전체 목록 가져올 수 있도록 가져오기 - 최지웅
4. 카테고리 클릭 했을 때 전체 일정 가져오기 - 서버와 얘기를 해야됨
5. 일정 삭제, 일정 라디오 클릭 api 가져오기 - 윤찬, 최지웅
6. 미분류 선택하면 카테고리 uuid는 default로 설정 ->
7. 참여자 추가 - + 버튼을 맨 앞에 추가하고 옆에는 이미지로만 참여자가 누군지 알 수 있게 하고 위에 전체 보기 했을 때 다이얼로그 or 프래그먼트든 화면을 띄어서 보여준다.
8. 사진 x버튼을 만들어 다시 기본값으로 변경하는 기능 있으면 좋겠다. -> x 누르면 (특정 url을 보내면 될 것 같다 서버와 얘기하기) - 윤찬
9. 로그아웃 하고 로그인 했을 때 home 두 번나오는 경우 - 윤찬
10. 로그인 되어있을 때 토큰이 유효한지? -> 서버하고 연결하기


# 22일차 데일리 스크럼
# 데일리 스크럼

- 각자 진행 상황 공유
- 남은 api 연결
- 백엔드 푸쉬 알림 적용하기
    - 일정 초대, 친구 추가할 때 푸쉬하기


# 23일차 데일리 스크럼
## 데일리 스크럼

### 백엔드

- ~~실패 작성 글 보기 기능~~
    - ~~일정 제목, 시작 시간, 마감 시간, 작성 글~~
- ~~일정 상세에 현재 사용자 추가~~
- ~~공유된 사람 삭제 시 메타데이터 생성 후 삭제 됨~~
- swagger
- docker 무중단
- ~~최초 로그인시 토큰 검증 → 가능하면~~

## 안드로이드

- 실패 작성글 api 연결하기
- 화면 토글 부분 버그 고치기
- 새로고침 기능 구현(일단 목표로 홈 화면을 진행한 후 카테고리 상세 부분에서도 진행할 예정)
- 위젯 구현하기
- 일정 상세 시 공유 부분에서의 문제점 백엔드 해결 후 완성하기


# 24일차 데일리 스크럼
- 무중단 배포
→ 우리 코드의 문제 1: 보통 코드 단에서 blue green을 나누지 않음

즉 blue-green 상태를 나누기 위한 별도의 docker compose 파일을 만들고 nginx 설정을 건드리는 경우가 잘 없음

대신 인스턴스를 2개 만들어서 각각 다른 ip 주소를 할당한 다음 도메인 주소에 대한 ip 주소를 변경해서 사용자를 다른 인스턴스로 유입되도록, 인프라 단에서 blue-green 배포 방식을 실현함

→ 우리 코드의 문제 2: blue-green 배포와 분산 배포가 혼용되어 있음

로드밸런싱을 위해 두 개의 포트로 분산 (분산 배포)와 docker-compose를 두 개로 나눈 것(blue-green)은 별개의 배포 방식, 개념 정립이 필요함

- ssh 터널링 설정

- swagger api
example value, schema가 모두 비어 있음 → 채워넣는 것이 좋을 듯 (모델 공유 적용하기)

- fcm 푸시 알림
안드로이드 기기 토큰 암호화 여부



