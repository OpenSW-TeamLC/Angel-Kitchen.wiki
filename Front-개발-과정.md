# 프로젝트 개요
천사식당 앱의 전반적인 부분 개발  
MVVM 디자인 패턴을 따르며, ViewModel 객체 초기화는 Delegation 패턴, 네트워크 및 로컬 DB 참조는 Repository 패턴을 사용하였다.  
그 외 재사용성이 많은 코드는 확장 함수를 사용하여 Boiler Plate 코드를 줄였다.

# 프로젝트 구조
![1차 개발보고서 frontend](https://user-images.githubusercontent.com/28133324/132522381-669967df-1e28-410c-a34b-bf6f846adfeb.png)
![struct](https://user-images.githubusercontent.com/28133324/132511814-cbd41343-db85-414b-a5f3-63dee0f26c9d.PNG)
중복 구조를 제거할 필요가 있어 보인다.

# 개발 내용
## Onboard 개발
### 1. Android Jetpack Navigation 사용
하나의 fragment로 사용하여 화면 교체 방식을 사용하려 했으나, Navigation이 코드 구성도 간편하고, 화면 전환 및 애니메이션 추가가 용이하여 Navigation을 사용하였다.

### 2. 움직이는 사진은 Lottie 사용
Lottie를 사용하여 사진이 움직이는 애니메이션을 추가하였다. 사실 공식 애니메이션 배포 사이트에선 우리가 추구하는 방향의 애니메이션이 많지 않아 선정에 어려움이 많았지만, 그렇다고 AE를 직접 구매할 여유도 없었기 때문에 그나마 천사식당 앱을 잘 표현할 수 있는 애니메이션을 선정하여 추가했다. 

## 기본 프로젝트 셋팅
### 1. DI
DI는 Dagger-Hilt를 사용했다. Repository 객체 생성 및 네트워크, DB를 참조할 때 사용하였다.
```kotlin
    // RetrofitModule.kt 중 일부
    // 동일 Retrofit 객체를 여러 개 반환하므로
    // @Qualifier를 사용하여 네이밍을 해야 한다.
    @Qualifier
    @Retention(AnnotationRetention.BINARY)
    annotation class AngelGetDataType

    @Singleton
    @Provides
    @AngelGetDataType
    fun provideGetRetroServiceInterfaceAngelThreeData(
        @AngelGetDataType retrofit: Retrofit
    ): AngelServiceInstance =
        retrofit.create(AngelServiceInstance::class.java)

    @Singleton
    @Provides
    @AngelGetDataType
    fun provideGetRetroInstanceAngelThreeData(): Retrofit =
        Retrofit.Builder()
            .baseUrl(baseAngelURL)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
```
### 2. Binding Activity, Fragment, Dialog Fragment
Kotlin Extension이 Deprecated된 이후, ViewBinding이 새롭게 등장하였다. Boiler Plate 코드를 줄이기 위해 다음과 같이 커스텀 클래스를 생성했다.
```kotlin
abstract class BindingFragment<T : ViewDataBinding>(
    @LayoutRes private val layoutRes: Int
) : Fragment() {
    private var _binding: T? = null
    protected val binding: T
        get() = requireNotNull(_binding)

    abstract fun initView()

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        _binding = DataBindingUtil.inflate(inflater, layoutRes, container, false)
        binding.lifecycleOwner = viewLifecycleOwner

        initView()

        return binding.root
    }

    override fun onDestroy() {
        super.onDestroy()
        _binding = null
    }
}
```
### 3. Extension
해상도에 맞는 Dialog를 출력하기 위한 PixelUtils, 간단한 값을 저장하기 위한 PreferenceUtil 등을 생성했다.
```kotlin
class PreferenceUtil @Inject constructor(
    application: Application
) {
    private val prefs: SharedPreferences =
        application.getSharedPreferences("prefs_name", Application.MODE_PRIVATE)

    fun getString(key: String, defaultValue: String) =
        prefs.getString(key, defaultValue).toString()

    fun setString(key: String, str: String) {
        prefs.edit().putString(key, str).apply()
    }
}
```
## 메인화면
### 1. Naver Map API 연동
메인 화면엔 Naver Map API를 사용하여 지도 화면을 띄웠다. 사용자 위치 중심 반경 3km 이내에 존재하는 무료 급식소를 출력하기 위해서이다. Naver Map같은 경우는 다른 activity 및 fragment에서도 출력이 필요하기 때문에 확장 함수로 처리하였다.  
```kotlin
fun Fragment.setNaverMapRender(
    @IdRes containerId: Int,
    supportFragmentManager: FragmentManager,
    callback: OnMapReadyCallback
) {
    val mapFragment = supportFragmentManager.findFragmentById(containerId) as MapFragment?
        ?: MapFragment.newInstance().also {
            supportFragmentManager.beginTransaction().add(containerId, it).commit()
        }
    mapFragment.getMapAsync(callback)
}
// ...생략
```

### 2. 마커 출력
사용자 위치 기준 반경 3km 이내에 있는 무료 급식소 위치를 마커를 사용하여 출력했다. 3km 내에 존재하는 무료 급식소의 위치는 서버를 통해 가져왔다. 또한, 서버에 무리를 주지 않기 위해 Naver Map 지도 이동이 완전히 끝나면 출력하도록 설정했다.
```kotlin
// 카메라 이동(제스처 이벤트)이 끝나면 서버에 급식소 위치 요청
naverMap.addOnCameraIdleListener {
    viewModel.getThreeData(
        AngelScanKitchenPostData(
            currentCameraPosition.target.latitude,
            currentCameraPosition.target.longitude,
            3
         )
     )
}

    // 서버에서 받아온 마커 출력
    viewModel.angelThreeDataList.observe(this, {
            naverMap.locationTrackingMode = LocationTrackingMode.NoFollow
            for (markerIndex in it.items.indices) {
                val marker = Marker()
                marker.position = LatLng(
                    it.items[markerIndex].latitude,
                    it.items[markerIndex].longitude
                )
                Timber.d(it.items[markerIndex].fcltyNm)
                marker.tag = it.items[markerIndex].fcltyNm
                marker.setOnClickListener {
                    infoWindow.open(marker)
                    true
                }
                markerList.add(marker)
            }
            Timber.d("---------------------------------")
            for (markerPosition in markerList) {
                // 현재 스크린에 보이는 카메라 위도 경도 좌표에서
                // 3km 범위 내에 마커가 존재하는지 확인
                if (withinSightMarker(
                        LatLng(
                            currentCameraPosition.target.latitude,
                            currentCameraPosition.target.longitude
                        ), markerPosition.position
                    )
                ) {
                    markerPosition.map = naverMap
                } else {
                    markerPosition.map = null
                }
            }
        })


    private val REFERANCE_LAT_X3 = 3 / 109.958489129649955    //마커 가시 반경 설정(현재 3km)
    private val REFERANCE_LNG_X3 = 3 / 88.74                  //마커 가시 반경 설정(현재 3km)

    // 마커를 현재 카메러 위치 기준 3km 내에 마커가 있는지 확인하는 메서드
    private fun withinSightMarker(currentPosition: LatLng, markerPosition: LatLng): Boolean {
        val withinSightMarkerLat =
            abs(currentPosition.latitude - markerPosition.latitude) <= REFERANCE_LAT_X3
        val withinSightMarkerLng =
            abs(currentPosition.longitude - markerPosition.longitude) <= REFERANCE_LNG_X3
        return withinSightMarkerLat && withinSightMarkerLng
    }
```
## 검색화면
### 1. 검색 창
검색 창은 Material Design을 참고하였다.
```xml
        <com.google.android.material.textfield.TextInputLayout
            android:id="@+id/tf_layout"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:hint="급식소 입력"
            app:endIconMode="clear_text"
            app:layout_constraintLeft_toLeftOf="parent"
            app:layout_constraintRight_toRightOf="parent"
            app:layout_constraintTop_toTopOf="parent"
            app:startIconDrawable="@drawable/ic_search">

            <com.google.android.material.textfield.TextInputEditText
                android:id="@+id/tf_et"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:inputType="text"
                android:maxLines="1"
                android:imeOptions="actionSearch|flagNoExtractUi"/>
            <requestFocus />
        </com.google.android.material.textfield.TextInputLayout>
```
### 2. Chip
Chip은 사용자에게 무엇을 검색할지 추천해주는 기능이다. 아직 이 기능은 완전하지 않으며, 추후 업데이트로 추가할 예정이다.
```xml 
<com.google.android.material.chip.ChipGroup
                android:layout_width="0dp"
                android:layout_height="wrap_content"
                app:chipSpacingHorizontal="12dp"
                app:singleLine="true">

                <com.google.android.material.chip.Chip
                    android:id="@+id/chip1"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="급식소" />
<!--생략...-->
```
### 3. 검색 리스트
검색 리스트는 사용자가 검색한 내용을 DB에 저장하여 앱을 재시작하여도 남아있도록 구현했다. 또한, 최근 검색어를 가장 최상단에 보이도록 설계했다. 또한, 사용자가 실시간으로 입력할 때 마다 검색 리스트가 사용자 입력 값 기준으로 실시간으로 바뀌도록 구현했다.
```kotlin
    // 내림차순 저장
    @Query("SELECT * FROM frag_search ORDER BY id DESC")
    fun getAllData(): Flow<List<SearchFragmentEntity>>
```
```kotlin
    // 사용자 입력 값 기준 내용을 반환하는 메서드
    @Query("SELECT * FROM frag_search WHERE word LIKE :searchQuery")
    fun searchDatabase(searchQuery: String): Flow<List<SearchFragmentEntity>>

    // TextWatcher Listener에서 입력된 텍스트가 달라질 때 마다 해당 메서드 호출 및 DB 참조하여 리스트 출력해주는 메서드
    private fun searchDatabase(query: String) {
        val searchQuery = "%$query%"
        viewModel.searchDatabase(searchQuery).observe(this, { list ->
            list.let { it ->
                recordAdapter.setData(it.distinctBy {
                    it.preSearchWord
                })
            }
        })
    }
```
## 검색 결과 화면
사용자가 검색한 단어를 서버에 보내서 그에 해당하는 급식소들의 위치를 받고, Naver Map에 마커로 출력했다. 하단에 Carousel RecyclerView를 추가하고, 리스트를 넘길 때마다 해당 급식소의 위치로 이동하고, 리스트를 터치하면 해당 급식소의 상세정보 Fragment가 출력된다.
```kotlin
// 마커 추가 및 카메라 이동 코드 일부
searchResultViewModel.getSearchData.observe(this, {
            for (i in it.items.indices) {
val marker = Marker()
                marker.position = LatLng(
                    it.items[i].latitude,
                    it.items[i].longitude
                )
                marker.map = naverMap
            }
            naverMap.moveCamera(
                CameraUpdate.toCameraPosition(
                    CameraPosition(
                        LatLng(
                            it.items[0].latitude,
                            it.items[0].longitude
                        ), 13.0
                    )
                )
            )
```

## 상세 정보 화면
사용자가 선택한 급식소의 상세 정보가 출력되고, 즐겨찾기 및 길 찾기 기능이 추가되어 있다. 
```kotlin
       // 즐겨찾기 기증 중 일부로, DB에 저장하는 부분이다.
        binding.ivBookmark.setOnClickListener {
            when (it.tag) {
                "none" -> {
                    searchResultViewModel.searchResultPlace.value!!.like = true
                    bottomSheetFragmentViewModel.insertBookmark(searchResultViewModel.searchResultPlace.value!!)
                    binding.ivBookmark.setImageResource(R.drawable.ic_star_fill)
                    binding.ivBookmark.tag = "set"
                    Snackbar.make(binding.mainContainer, "저장되었습니다", LENGTH_SHORT).show()
                }
```
```kotlin
       // 길 찾기 버튼을 누르면 DirectionAttachActivity로 이동한다.
        binding.btnFind.setOnClickListener {
            val intent = Intent(activity, DirectionAttachActivity::class.java)
            intent.putExtra("share_address", binding.tvAddress.text.toString())
            startActivity(intent)
        }
```
## 길 찾기 화면
사용자가 입력 혹은 급식소 찾기 화면에서 찾은 무료 급식소의 위치를 사용자 위치에서부터 경로를 찾아주는 화면이다. 경로찾는 기능은 Naver Direction 5를 사용했다.
```kotlin
locationCallback = object : LocationCallback() {
            override fun onLocationResult(location: LocationResult) {
                super.onLocationResult(location)
                currentLocation = location.lastLocation
                val lat = currentLocation.latitude
                val lng = currentLocation.longitude
                currentLocationLatLng = "$lng,$lat"
                viewModel.getReverseGeoApi(
                    "apiKeyId",
                    "apiKey",
                    currentLocationLatLng
                )
            }
        }
```

## 즐겨찾기
사용자가 급식소 검색 화면에서 추가한 무료 급식소를 나타내는 곳이다. Room DB를 사용하여 사용자에게 출력시켰다. 또한, 사용자가 최근에 추가한 항목을 기준으로 상단에 추가시켰다. 그리고 왼쪽으로 슬라이드하면 즐겨찾기 항목이 삭제될 수 있도록 구현했다.
```kotlin
        // 즐겨찾기 추가
        viewModel.getAllData().observe(this, {
            bookmarkAdapter.setData(it)
        })
```
```kotlin
        // 왼쪽으로 슬라이드 시 리스트 항목 삭제
        ItemTouchHelper(object : ItemTouchHelper.SimpleCallback(0, ItemTouchHelper.LEFT) {
            override fun onMove(
                recyclerView: RecyclerView,
                viewHolder: RecyclerView.ViewHolder,
                target: RecyclerView.ViewHolder
            ): Boolean = true

            override fun onSwiped(viewHolder: RecyclerView.ViewHolder, direction: Int) {
                viewModel.deleteBookmark(viewModel.getAllData().value!![viewHolder.adapterPosition].number)
                Snackbar.make(binding.container, "삭제되었습니다.", LENGTH_SHORT).show()
            }
        }).apply {
            attachToRecyclerView(binding.rvBookmark)
        }
    }
```
## 설정화면
설정화면에 어떤 항목을 추가해야 할지 의논중이라 현재는 사용한 OpenSource만을 출력했다.
```kotlin
val notices = listOf(
            Notice("Logger", ApacheLicense20, "https://github.com/JakeWharton/timber", Copyright("Wharton", 2013)),
            Notice("android-stepper", ApacheLicense20, "https://github.com/acefalobi/android-stepper", Copyright("Ayomide Falobi", 2020)),
            Notice("TedPermission", ApacheLicense20, "https://github.com/ParkSangGwon/TedPermission", Copyright("Ted Park", 2021)),
            // 생략...
```
## 기타
### 1. Glide vs Coil
 요즘 많이 사용하는 이미지 라이브러리는 Glide이다. 다른 라이브러리들 중 상당히 가볍고, 사용하기도 편해서 많이 사용하고 있다. 그러나 최근에 출시된 Coil 라이브러리가 떠오르고 있다. Coil은 코루틴을 사용한 라이브러리로, 상당히 빠르고 가볍다. 고화질 이미지 처리에서도 코루틴을 사용했기 때문에 메모리를 더욱 적게 사용하는 모습을 볼 수 있다. 물론 최근 출시된 만큼 안전성이 많이 떨어지지만, Glide보다 사용하기 쉽고, Kotlin 친화적이라 이번 프로젝트에선 Coil을 사용했다.  
[[관련자료]](https://jizard.tistory.com/224)