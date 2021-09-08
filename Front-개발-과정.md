# 프로젝트 개요
천사식당 앱의 전반적인 부분 개발  
MVVM 디자인 패턴을 따르며, ViewModel 객체 초기화는 Delegation 패턴, 네트워크 및 로컬 DB 참조는 Repository 패턴을 사용하였다.  
그 외 재사용성이 많은 코드는 확장 함수를 사용하여 Boiler Plate 코드를 줄였다.

# 프로젝트 구조
![struct](https://user-images.githubusercontent.com/28133324/132511814-cbd41343-db85-414b-a5f3-63dee0f26c9d.PNG)
중복 구조를 제거할 필요가 있어 보인다.

# 개발 내용
## Onboard 개발
### 1. Android Jetpack Navigation 사용
하나의 fragment로 사용하여 화면 교체 방식을 사용하려 했으나, Navigation이 코드 구성도 간편하고, 화면 전환 및 애니메이션 추가가 용이하여 Navigation을 사용하였다.

### 2. 움직이는 사진은 Lottie 사용
Lottie를 사용하여 사진이 움직이는 애니메이션을 추가하였다. 사실 공식 애니메이션 배포 사이트에선 우리가 추구하는 방향의 애니메이션이 많지 않아 선정에 어려움이 많았지만, 그렇다고 AE를 직접 구매할 여유도 없었기 때문에 그나마 천사식당 앱을 잘 표현할 수 있는 애니메이션을 선정하여 추가했다. 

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
// 카메라 이동이 끝나면 서버에 급식소 위치 요청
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
```
