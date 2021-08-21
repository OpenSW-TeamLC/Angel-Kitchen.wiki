프로젝트 개요
===
천사식당 앱 개발을 위한 프론트 파트 개발

naver Map API 네이버 지도, 마커를 렌더링하고 diretions 5 API를 활용하여 도보경로를 맵에 렌더링합니다. 

ODsay API를 활용하여 및 급식소까지의 대중교통경로를 파악하여 출력합니다. 
- - -
프로젝트 구조
===
<img src = "https://user-images.githubusercontent.com/33346331/106587035-75bbc980-658c-11eb-8a2b-684cb33a8ec9.png"/>

- naver MAP 렌더링, 무료급식소 위치 마커 렌더링
- 경로검색 : 도보 naver diretions 5 API 검색, 대중교통 ODSay API 경로 검색 후 naver MAP API에 경로 렌더링

- - -
개발 내용
===
## naver MAP 렌더링
<img src = "https://user-images.githubusercontent.com/33346331/106712936-081ba600-663d-11eb-9d07-7345c158f805.png"/>

> 화면 구성(activity_main.xml)

    <FrameLayout
        android:id="@+id/map"
        android:name="com.naver.maps.map.MapFragment"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_weight="6.5"
        android:layout_marginBottom="10dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent" />

    <com.google.android.material.bottomnavigation.BottomNavigationView
        android:id="@+id/bottom_navigation"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_centerHorizontal="true"
        android:background="#fff"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:menu="@menu/navi_menu" />
> Fragment에 naver MAP 렌더링
     override fun onCreate(savedInstanceState: Bundle?) {
         val mapFragment = fm.findFragmentById(R.id.map) as MapFragment?
            ?: MapFragment.newInstance().also {
                fm.beginTransaction().add(R.id.map, it).commit()
            }
        mapFragment.getMapAsync(this)
     }
<img src = "https://user-images.githubusercontent.com/33346331/106716983-6b5c0700-6642-11eb-841e-8fa2c99164be.png"/>

> 렌더링 확인

## naver MAP API를 활용하여 현재 위치 파악과 naver Directions 5 API를 활용한 도보 경로탐색 후 Naver MAP의 렌더링
<img src = "https://user-images.githubusercontent.com/33346331/106864092-c5c19a00-670c-11eb-90ff-c75017b34978.png"/>

> Directions 5 API 응답값(JSON)
    {
    "code": 0,
    "message": "길찾기를 성공하였습니다.",
    "currentDateTime": "2021-08-20T14:45:34",
    "route": {
        "trafast": [
            {
                "summary": {
                    "start": {
                        "location": [
                            127.1058342,
                            37.3597078
                        ]
                    },
                    "goal": {
                        "location": [
                            129.0759853,
                            35.1794697
                        ],
                        "dir": 2
                    },
                    "distance": 382403,
                    "duration": 15372873,
                    "bbox": [
                        [
                            127.0833901,
                            35.1793188
                        ],
                        [
                            129.0817364,
                            37.3599059
                        ]
                    ],
                    "tollFare": 24500,
                    "taxiFare": 319900,
                    "fuelPrice": 46027
                },
                "path": [
                    [
                        127.1059968,
                        37.3597093
                    ],

                    ....

                    [
                        129.0764276,
                        35.1795108
                    ],
                    [
                        129.0762855,
                        35.1793188
                    ]
                ],
                "section": [
                    {
                        "pointIndex": 654,
                        "pointCount": 358,
                        "distance": 22495,
                        "name": "죽양대로",
                        "congestion": 1,
                        "speed": 60
                    },
                    {
                        "pointIndex": 3059,
                        "pointCount": 565,
                        "distance": 59030,
                        "name": "낙동대로",
                        "congestion": 1,
                        "speed": 89
                    },
                    {
                        "pointIndex": 4708,
                        "pointCount": 433,
                        "distance": 23385,
                        "name": "새마을로",
                        "congestion": 1,
                        "speed": 66
                    }
                ],
                "guide": [
                    {
                        "pointIndex": 1,
                        "type": 3,
                        "instructions": "정자일로1사거리에서 '성남대로' 방면으로 우회전",
                        "distance": 21,
                        "duration": 4725
                    },
                    {
                        "pointIndex": 8,
                        "type": 3,
                        "instructions": "불정교사거리에서 '수원·용인, 미금역' 방면으로 우회전",
                        "distance": 186,
                        "duration": 42914
                    },

 					....

                    {
                        "pointIndex": 6824,
                        "type": 14,
                        "instructions": "연산교차로에서 '서면교차로, 시청·경찰청' 방면으로 오른쪽 1시 방향",
                        "distance": 910,
                        "duration": 125240
                    },
                    {
                        "pointIndex": 6842,
                        "type": 88,
                        "instructions": "목적지",
                        "distance": 895,
                        "duration": 111333
                    }
                ]
            }
        ]
    }
}


> 현재 위치 추척 및 Directions 5 API 활용 

    this.naverMap = naverMap
    naverMap.locationSource = locationSource
    naverMap.locationTrackingMode = LocationTrackingMode.Follow
    naverMap.addOnLocationChangeListener { location ->
    val APIKEY_ID = "{naver API ID 값}"
    val APIKEY = "{naver API KEY 값}"
    val retrofit = Retrofit.Builder().baseUrl("https://naveropenapi.apigw.ntruss.com/map-direction/").
                addConverterFactory(GsonConverterFactory.create()).
                build()
    val api = retrofit.create(NaverAPI::class.java)
    //길찾기 API 호출
    val callgetPath = api.getPath(APIKEY_ID, APIKEY,"${location.longitude},${location.latitude}", "126.97822,37.55855")
    callgetPath.enqueue(object : Callback<ResultPath> {
        override fun onResponse(
            call: Call<ResultPath>,
            response: Response<ResultPath>
        ) {
                var path_cords_list = response.body()?.route?.traoptimal
                val path = PathOverlay()
                //MutableList에 add 기능 쓰기 위해 더미 원소 하나 넣어둠
                val path_container : MutableList<LatLng>? = mutableListOf(LatLng(0.1,0.1))
                if (path_cords_list != null) {
                    for(path_cords in path_cords_list){
                        for(path_cords_xy in path_cords?.path){
                            //구한 경로를 하나씩 path_container에 추가해줌
                            path_container?.add(LatLng(path_cords_xy[1], path_cords_xy[0]))
                        }
                    }
                    //더미원소 드랍후 path.coords에 path들을 넣어줌.
                    path.coords = path_container?.drop(1)!!
                    path.color = Color.RED
                    path.map = naverMap
                }
            }

         override fun onFailure(call: Call<ResultPath>, t: Throwable) {
             //TODO("Not yet implemented")
            }

        })
    }

<img src = "https://user-images.githubusercontent.com/33346331/106864099-c6f2c700-670c-11eb-9350-1f889f0504fc.png"/>


## ODSay API를 활용하여 대중 교통 경로탐색 후 Naver MAP의 렌더링
<img src = "https://user-images.githubusercontent.com/33346331/107037406-604dd600-67fe-11eb-99c0-956595dcef9c.png"/>
> ODSay 응답값(JSON)
    {
	"result": {
		"searchType": 0,
		"outTrafficCheck": 0,
		"busCount": 5,
		"subwayCount": 2,
		"subwayBusCount": 5,
		"pointDistance": 21703,
		"startRadius": 700,
		"endRadius": 700,
		"path": [
			{
				"pathType": 1,
				"info": {
					"trafficDistance": 33500,
					"totalWalk": 800,
					"totalTime": 77,
					"payment": 1650,
					"busTransitCount": 0,
					"subwayTransitCount": 1,
					"mapObj": "3:2:322:352",
					"firstStartStation": "불광",
					"lastEndStation": "오금",
					"totalStationCount": 30,
					"busStationCount": 0,
					"subwayStationCount": 30,
					"totalDistance": 34300,
					"totalWalkTime": -1
				},
				"subPath": [
					{
						"trafficType": 3,
						"distance": 498,
						"sectionTime": 7
					},
					{
						"trafficType": 1,
						"distance": 33500,
						"sectionTime": 65,
						"stationCount": 30,
						"lane": [
							{
								"name": "수도권 3호선",
								"subwayCode": 3,
								"subwayCityCode": 1000
							}
						],
						"startName": "불광",
						"startX": 126.93023,
						"startY": 37.610072,
						"endName": "오금",
						"endX": 127.128827,
						"endY": 37.502685,
						"way": "오금",
						"wayCode": 2,
						"door": "null",
						"startID": 322,
						"endID": 352,
						"startExitNo": "8",
						"startExitX": 126.92942479858755,
						"startExitY": 37.6113036211095,
						"endExitNo": "4",
						"endExitX": 127.12795185125601,
						"endExitY": 37.50154899799292,
						"passStopList": {
							"stations": [
								{
									"index": 0,
									"stationID": 322,
									"stationName": "불광",
									"x": "126.930237",
									"y": "37.610076"
								},
								{
									"index": 1,
									"stationID": 323,
									"stationName": "녹번",
									"x": "126.93578",
									"y": "37.600879"
								},
							    ....
								{
									"index": 29,
									"stationID": 351,
									"stationName": "경찰병원",
									"x": "127.124212",
									"y": "37.495702"
								},
								{
									"index": 30,
									"stationID": 352,
									"stationName": "오금",
									"x": "127.128828",
									"y": "37.502689"
								}
							]
						}
					},
					{
						"trafficType": 3,
						"distance": 302,
						"sectionTime": 5
					}
				]
			},
            ....
    }
> 현재 위치 추척 및 ODSay API 활용 
    this.naverMap = naverMap
    naverMap.locationSource = locationSource
    naverMap.locationTrackingMode = LocationTrackingMode.Follow
    naverMap.addOnLocationChangeListener { location ->
        if (isFirstLocation) {
                odsayService = ODsayService.init(this, "{api KEY}")
                odsayService?.setReadTimeout(3000)
                odsayService?.setConnectionTimeout(3000)
                odsayService?.requestSearchPubTransPath("${location.longitude}","${location.latitude}","127.126936754911","37.5004198786564","0","0","0",object : OnResultCallbackListener {
                    override fun onSuccess(oDsayData: ODsayData, api: API) {
                        jsonObject = oDsayData.json.getJSONObject("result")
                        val odsay_path = PathOverlay()
                        val odsay_container : MutableList<LatLng>? = mutableListOf(LatLng(0.1,0.1))
                        var pathobject: JSONArray? =jsonObject?.getJSONArray("path")
                        var i=0
                        var pathsub:JSONObject?=pathobject?.getJSONObject(0)
                        var pathobject1: JSONArray?=pathsub?.getJSONArray("subPath")
                        var pathsub1:JSONObject?=pathobject1?.getJSONObject(1)
                        var pathobject2:JSONObject?=pathsub1?.getJSONObject("passStopList")
                        var pathsub2: JSONArray?=pathobject2?.getJSONArray("stations")
                        while(i < pathsub2?.length()!!) {
                            var pathobject3:JSONObject?=pathsub2?.getJSONObject(i)
                            var odsay_lat= (pathobject3?.getString("x"))?.toDouble()!!
                            var odsay_long= (pathobject3?.getString("y"))?.toDouble()!!
                            odsay_container?.add(LatLng(odsay_long,odsay_lat))
                            i++
                        }
                        odsay_path.coords = odsay_container?.drop(1)!!
                        odsay_path.color = Color.RED
                        odsay_path.map = naverMap
                    }

                    override fun onError(p0: Int, p1: String?, p2: API?) {
                        TODO("Not yet implemented")
                    }
            }
        )
    }
### 3. 결과
<img src = "https://user-images.githubusercontent.com/33346331/107042077-aa39ba80-6804-11eb-8d9a-f10777c563cc.png"/>

> 현재 위치에서의 및 경로 탐색 결과 화면 


> 첫 현재 위치에서의 경로 탐색 후 더 이상의 경로탐색을 허용하지 않도록 처리하였다.
- - -
TMI
===

## 경로 탐색 API들의 횟수제한
<img src = "https://user-images.githubusercontent.com/33346331/106585885-288b2800-658b-11eb-9080-218d27dd2654.png"/>