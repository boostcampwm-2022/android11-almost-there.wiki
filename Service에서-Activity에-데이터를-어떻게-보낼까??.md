## Bound Service란?

- Component(Activity, Fragment 등)들이 Service와 상호작용하여 send Request, receive response, perform IPC 등과 같은 동작을 수행할 수 있도록 interface를 제공하는 Service

## Bound Service 구현 방법

- bindService(intent, serviceConnection, flag)
    - 이미 존재하는 Service에 bind를 할 수도 있고, bindService로 새로운 Service를 만들 수 있다.
    
    ### ServiceConnection
    
    Service와의 Connection을 Monitor하는 class
    
    → `Component`가 가지고 있어야 하는 class
    
    - onServiceConnected(className, IBinder)
        
        → IBinder를 Service의 Binder로 캐스팅해서 통신을 할 수 있음
        
    - onServiceDisconnected(className)
    
    ```kotlin
    private val serviceConnection by lazy {
            object : ServiceConnection {
                override fun onServiceConnected(name: ComponentName?, service: IBinder?) {
                }
    
                override fun onServiceDisconnected(name: ComponentName?) {
                }
            }
        }
    ```
    

## Binder 객체

- Component - Service 상호작용의 interface 역할을 하는 객체
    - `Service`에서는 onBind()함수에서 리턴을 해 주고
    - `Component`에서는 ServiceConnection에서 `onServiceConnected` 의 Parameter로 받아온다

<aside>
💡 `Messanger`방법, `AIDL`방법이 추가적으로 있지만 해당 방법들은 `여러 프로세스에서` 해당 Service에 접근을 할 때 사용한다.

</aside>

<aside>
💡 서비스가 Client와 같은 프로세스에서 동작을 할 대 권장이 되고, 이는 매우 일반적인 상황이다.

</aside>

## 코드

```kotlin
class LocalService : Service() {
    // Binder given to clients
    private val binder = LocalBinder()

    // Random number generator
    private val mGenerator = Random()

    /** method for clients  */
    val randomNumber: Int
        get() = mGenerator.nextInt(100)

    /**
     * Class used for the client Binder.  Because we know this service always
     * runs in the same process as its clients, we don't need to deal with IPC.
     */
    inner class LocalBinder : Binder() {
        // Return this instance of LocalService so clients can call public methods
        fun getService(): LocalService = this@LocalService
    }

    override fun onBind(intent: Intent): IBinder {
        return binder
    }
}
```

```kotlin
class BindingActivity : Activity() {
    private lateinit var mService: LocalService
    private var mBound: Boolean = false

    /** Defines callbacks for service binding, passed to bindService()  */
    private val connection = object : ServiceConnection {

        override fun onServiceConnected(className: ComponentName, service: IBinder) {
            // We've bound to LocalService, cast the IBinder and get LocalService instance
            val binder = service as LocalService.LocalBinder
            mService = binder.getService()
            mBound = true
        }

        override fun onServiceDisconnected(arg0: ComponentName) {
            mBound = false
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.main)
    }

    override fun onStart() {
        super.onStart()
        // Bind to LocalService
        Intent(this, LocalService::class.java).also { intent ->
            bindService(intent, connection, Context.BIND_AUTO_CREATE)
        }
    }

    override fun onStop() {
        super.onStop()
        unbindService(connection)
        mBound = false
    }

    /** Called when a button is clicked (the button in the layout file attaches to
     * this method with the android:onClick attribute)  */
    fun onButtonClick(v: View) {
        if (mBound) {
            // Call a method from the LocalService.
            // However, if this call were something that might hang, then this request should
            // occur in a separate thread to avoid slowing down the activity performance.
            val num: Int = mService.randomNumber
            Toast.makeText(this, "number: $num", Toast.LENGTH_SHORT).show()
        }
    }
}
```

## BoundService의 특징

- A bound service typically lives only while it serves another application component and does not run in the background indefinitely.
    
    → bound service는 `component가 bind되어 있는 동안`만 살아 있다.
    
- If you do allow your service to be started and bound, then when the service has been started, the system does *not* destroy the service when all clients unbind. Instead, you must explicitly stop the service by calling `[stopSelf()](https://developer.android.com/reference/android/app/Service#stopSelf())` or `[stopService()](https://developer.android.com/reference/android/content/Context#stopService(android.content.Intent))`.
    
    → Service를 start 한 후 이후에 bind를 하게 될 경우에는 unbind가 발생해도 Service를 종료시키지 않는다.
    
- Service에 여러 Connection을 만들 수 있지만 IBinder는 단 하나만 리턴한다.
    
    → 마지막 Connection이 사라질 경우 시스템은 Service를 제거한다.
    
- You should always trap `[DeadObjectException](https://developer.android.com/reference/android/os/DeadObjectException)` exceptions, which are thrown when the connection has broken. This is the only exception thrown by remote methods.

## Bound Service의 Lifecycle

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/071c31f8-0e22-498f-a86a-91eaaea0d59b/Untitled.png)

## Service에서 Activity로 Event를 전달 할 방법이 없을까??

### Messenger사용

→ [[안드로이드 공식문서](https://developer.android.com/guide/components/bound-services)](https://developer.android.com/guide/components/bound-services)에서 설명해 주는 방법

→ Os의 IPC 중 Message Passing의 방법

→ Service와 Component 서로 각자의 수신 Handler를 만들어 관리하고, 상대방의 Handler에게 메세지를 보내는 방법

**Service 코드**

```kotlin
class MyService : Service() {

    class IncomingHandler: Handler(Looper.getMainLooper()){
        override fun handleMessage(msg: Message) {
            super.handleMessage(msg)

            when (msg.what){
                1 -> {
                    clients.add(msg.replyTo)
                }
                2 -> {
                    clients.remove(msg.replyTo)
                }
            }
        }
    }

    private val serviceMessenger = Messenger(IncomingHandler())

    private val client: FusedLocationProviderClient by lazy {
        LocationServices.getFusedLocationProviderClient(this)
    }

    private val callback = object : LocationCallback() {
        override fun onLocationResult(p0: LocationResult) {
            super.onLocationResult(p0)
            val loc = p0.lastLocation
            loc?.let {
                val curTime = it.time
                clients.forEach { messenger ->
                    Log.d("123123", messenger.toString())
                    val message = Message()
                    message.obj = "lat: ${it.latitude}, lon: ${it.longitude}"
                    messenger.send(message)
                }
                time = curTime
            }
        }
    }

    override fun onBind(p0: Intent?): IBinder? = serviceMessenger.binder

    @SuppressLint("MissingPermission")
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
				...
        startForeground(101, notification)
    }

    override fun onDestroy() {
        super.onDestroy()
        client.removeLocationUpdates(callback)
    }

    companion object {
        private val clients = arrayListOf<Messenger>()
    }
}
```

Activity 코드

```kotlin
class MainActivity : AppCompatActivity() {
    private val binding by lazy {
        ActivityMainBinding.inflate(layoutInflater)
    }

    private var msgService: Messenger? = null
    private val replyMessenger = Messenger(ReplyHandlerMsg())

    private val connection by lazy {
        object : ServiceConnection {
            override fun onServiceConnected(name: ComponentName?, service: IBinder?) {
                msgService = Messenger(service)

                kotlin.runCatching {
                    val msg = Message.obtain(null, 1).apply {
                        replyTo = replyMessenger
                    }

                    msgService?.send(msg)
                }
            }

            override fun onServiceDisconnected(name: ComponentName?) {
            }
        }
    }

    class ReplyHandlerMsg : Handler(Looper.getMainLooper()) {
        override fun handleMessage(msg: Message) {
            super.handleMessage(msg)
            Log.d("123123", msg.obj.toString())
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(binding.root)

        binding.startButton.setOnClickListener {
            startService(Intent(this, ServiceTwo::class.java))

            bindService(
                Intent(this, ServiceTwo::class.java),
                connection,
                Context.BIND_AUTO_CREATE
            )
        }

        binding.stopButton.setOnClickListener {
            unbindService(connection)
        }
    }
}
```

- Service는 자기 자신을 지칭하는 Messenger 객체를 생성하고, onBind() 함수에서 해당 Messenger의 binder를 리턴한다.
- Activity는 Service에 bindService 요청을 보낸다.
    - onServiceConnected 콜백 함수로 받아온 IBinder 객체를 통해 Service측 Messenger를 만든다.
    - 자기 자신의 Messenger를 담아서 Service측 Messenger에 등록 요청을 보낸다.
- Service에서는 Activity에서 등록 message를 받아 Activity측 Messenger를 만들어 관리한다.
- 이제 서로의 Messenger 객체를 통해 서로에게 메세지를 전달하고, 수신측에서는 Handler를 통해 메세지를 처리한다.
    - 메세지 전송은 Messenger에게, 수신 시 행동은 Handler를 통해 처리한다.

### Event Bus 사용

→ 디자인 패턴 중 Pub-Sub 패턴을 사용하는 방법

→ 매우 간단한 사용 방법을 제공한다.

1. Event 클래스를 만든다.
    
    ```kotlin
    data class MessageEvent(
        val msg: String
    )
    ```
    
2. 수신자 역할은 자기 자신을 subscriber로 등록하고, 수신시의 행동을 정의한다.
    
    ```kotlin
    override fun onStart() {
            super.onStart()
            EventBus.getDefault().register(this)
        }
    
        override fun onDestroy() {
            super.onDestroy()
            EventBus.getDefault().unregister(this)
        }
    ```
    
    ```kotlin
    @Subscribe
        fun handleSomethingElse(event: MessageEvent) {
            Log.d("123123", event.msg)
        }
    ```
    
3. 발행자는 event를 발행한다.
    
    ```kotlin
    EventBus
    	.getDefault()
    	.post(MessageEvent("lat: ${it.latitude}, lon: ${it.longitude}"))
    ```
    

[https://github.com/greenrobot/EventBus](https://github.com/greenrobot/EventBus)

[https://learn.microsoft.com/en-us/azure/architecture/patterns/publisher-subscriber](https://learn.microsoft.com/en-us/azure/architecture/patterns/publisher-subscriber)