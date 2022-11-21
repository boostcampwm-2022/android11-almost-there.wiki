## 목표
<b> foregroundService에서 내 실시간 위치를 가져와 Server에 전송을 하고, 그 위치를 실시간으로 Map 위에 표시한다.

## 적용 코드
<b>MainActivity.kt

```kotlin
class MainActivity : AppCompatActivity() {
    private val binding by lazy {
        ActivityMainBinding.inflate(layoutInflater)
    }

    private val fireStore: FirebaseFirestore by lazy {
        Firebase.firestore
    }

    private var isMapReady = false
    private var marker: TMapMarkerItem? = null

    private val bitmap by lazy {
        ContextCompat.getDrawable(this, R.drawable.bug)?.toBitmap()
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(binding.root)

        binding.startButton.setOnClickListener {
            startService(Intent(this, LocationByFusedLocationProviderService::class.java))
        }

        binding.stopButton.setOnClickListener {
            stopService(Intent(this, LocationByFusedLocationProviderService::class.java))
        }

        binding.map.apply {
            setSKTMapApiKey(APP_KEY)
            setOnMapReadyListener {
                isMapReady = true
            }
        }

        fireStore.collection("UserInfo").document("MyLocation")
            .addSnapshotListener { value, _ ->
                if (isMapReady) {
                    value?.let {
                        val latOnServer = it.get("lat")
                        val lonOnServer = it.get("lon")
                        if (latOnServer != null && lonOnServer != null) {
                            val lat = latOnServer.toString().toDouble()
                            val lon = lonOnServer.toString().toDouble()

                            if (marker == null) {
                                marker = TMapMarkerItem().apply {
                                    id = "My Location"
                                    icon = bitmap
                                }
                            }
                            val curPoint = TMapPoint(lat, lon)
                            requireNotNull(marker).tMapPoint = curPoint

                            binding.map.apply {
                                setCenterPoint(lat, lon)
                                zoomLevel = DEFAULT_ZOOM_LEVEL
                                removeTMapMarkerItem("My Location")
                                addTMapMarkerItem(marker)
                            }
                        }
                    }
                }
            }
    }

    companion object {
        private const val DEFAULT_ZOOM_LEVEL = 15

    }
}

```
- setOnMapReadyListener 에서 맵의 Ready상태가 되어야 정상적으로 Map 을 활용할 수 있다

<br/>
<b>LocationByFusedLocationProviderService.kt

```kotlin
class LocationByFusedLocationProviderService : Service() {
    override fun onBind(p0: Intent?): IBinder? = null

    var time = 0L

    private val db = Firebase.firestore

    private val client: FusedLocationProviderClient by lazy {
        LocationServices.getFusedLocationProviderClient(this)
    }

    private val callback = object : LocationCallback() {
        override fun onLocationResult(p0: LocationResult) {
            super.onLocationResult(p0)
            val loc = p0.lastLocation
            loc?.let {
                val curTime = it.time
                db.collection("Collection").document("My Location")
                    .set(
                        mapOf(
                            "lat" to it.latitude,
                            "lon" to it.longitude,
                            "time" to curTime - time
                        )
                    )
                time = curTime
            }
        }
    }

    override fun onCreate() {
        super.onCreate()
        client.requestLocationUpdates(
            LocationRequest.Builder(Priority.PRIORITY_HIGH_ACCURACY, 1000 * 4).build(),
            callback,
            Looper.getMainLooper()
        )
    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        startForeground()
        return super.onStartCommand(intent, flags, startId)
    }

    private fun startForeground() {
        val notification = buildNotification()

        startForeground(101, notification)
    }

    override fun onDestroy() {
        super.onDestroy()
        client.removeLocationUpdates(callback)
    }
}
```

<b> activity_main.xml
```kotlin
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <com.skt.tmap.TMapView
        android:id="@+id/map"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        app:layout_constraintBottom_toTopOf="@id/startButton"
        app:layout_constraintTop_toTopOf="parent" />

    <Button
        android:id="@+id/startButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="시작"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toStartOf="@id/stopButton"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/map" />

    <Button
        android:id="@+id/stopButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="종료"
        app:layout_constraintBottom_toBottomOf="@id/startButton"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toEndOf="@id/startButton"
        app:layout_constraintTop_toTopOf="@id/startButton" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

## 적용 화면
![KakaoTalk_Photo_2022-11-19-14-04-39](https://user-images.githubusercontent.com/75927312/202835214-8a03ddc5-4e05-49c2-a21a-6846f5297477.jpeg)
