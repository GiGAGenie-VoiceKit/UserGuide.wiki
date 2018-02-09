# Voice Kit Android lib

## 1. 배포
  1. OllehSpeech.jar <br>
     음성인식을 구현하는 클래스를 Export한 jar파일
  1. Libnetworkasr.so <br>
     서버와 통신을 전담하여 처리하는 라이브러리 파일
  1. Libspeexcodec.so <br>
     서버와 통신시 사용하는 음성 코덱 라이브러리
  1. Ping.so <br>
     네트웍 핑 라이브러리

## 2. 사용 방법
###  1. 라이브러리 추가
- 음성 검색을 사용하기 위해서는 자신의 프로젝트에 먼저 OllehSpeech.jar파일을 추가해야 하며 추가하는 방법은 아래 2가지이다
  * 프로젝트에 포함 <br>
         프로젝트에 폴더를 하나 생성하고 폴더에 OllehSpeech.jar 파일을 복사한다. 그리고 프로젝트의 “Build Path”에서 “Add JARs” 버
         튼을 통해 jar파일을 추가한다.

![](https://github.com/GiGAGenie-VoiceKit/UserGuide/blob/master/aos_1.png) 
   
   * 프로젝트 외부에서 추가 <br>
          OllehSpeech.jar파일을 하나 두고 여러 프로젝트에서 공통으로 사용하고자 할 경우 OllehSpeech.jar파일을 특정폴더에 복사한 
          후 프로젝트의 “Build Path”에서 “Add External JARs” 버튼을 통해 jar파일을 추가한다.

![](https://github.com/GiGAGenie-VoiceKit/UserGuide/blob/master/aos_2.png) 

- 네트웍 라이브러리, 음성코덱 라이브러리는 프로젝트내에 libs\armeabi폴더를 생성하고 생성된 폴더 내에 복사한다. 복사 후 이클립스의 프로젝트에서 “Refresh”를 선택하면 추가한 파일이 프로젝트에 보인다.

![](https://github.com/GiGAGenie-VoiceKit/UserGuide/blob/master/aos_3.png) 

### 2. 프로젝트 설정
  2.1 user permisson 추가

라이브러리가 동작하기 위해 인터넷 접속, 음성녹음 등의 권한이 있어야 하므로 반드시 아래 내용이 추가되어야 한다.

<uses-permission android:name="android.permission.INTERNET"></uses-permission>
<uses-permission android:name="android.permission.RECORD_AUDIO"></uses-permission>
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"></uses-permission>
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE"></uses-permission>
<uses-permission android:name="android.permission.READ_CONTACTS"></uses-permission>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"></uses-permission>
<uses-permission android:name="android.permission.READ_PHONE_STATE"></uses-permission>
<uses-permission android:name="android.permission.WAKE_LOCK"></uses-permission>
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"></uses-permission>
<uses-permission android:name="android.permission.RESTART_PACKAGES"/>

  2.2 API 레벨은 7이상으로 설정한다


### 3. 설명
3.1 SpeechRecognition : 음성인식을 담당하는 클래스
* Initialize
  * 설명 : 초기화
  * 파라미터 
  1. context : Acitivity의 Context
  1. iServiceType : KT로부터 전달 받은 서비스 키
  1. iMediaType : NetworkASR 값
  1. Handler : 이벤트를 받을 이벤트 핸들러
  1. trIPAddress : 음성인식 서버 주소, URL일 경우 내부적으로 자동 변환됨
  1. iPort : 음성인식 서버 포트
  * 리턴값 : boolean

* setAuth
  * 설명 : 음성인식 키 Auth 세팅
  * 파라미터 
  1. userName : 시스템 인증 및 사용자인증 Authorization 의 client_id 입니다
  1. password : 시스템 인증 및 사용자인증 Authorization 의 client_password 입니다
  1. svcid : 서비스키 인증의 svcId 입니다
  1. keyid : 서비스키 인증의 keyId 입니다
  * 리턴값 : 없음

* startRecognition
  * 설명 : 음성인식 시작
  * 파라미터 : 없음
  * 리턴값 : boolean

ex) 

        mSR = new SpeechRecognition();       
 
	if (mSR.initialize(this, iServiceType, iMediaType, RecorderHandler,
				SESSION_IP, SESSION_PORT) == true) {

                        setAuth(username, password, svcid, keyed);

			if (mSR.startRecognition() == false) 
                                mSR.destroy();
				finish();
			else {
				
			}
        }
        else finish();


* destroy
  * 설명 : 내부 메모리를 해제하는 것이며Activity 종료시에 호출해야 함
  * 파라미터 : 없음
  * 리턴값 : 없음

* checkRetry
  * 설명 : 음성인식 실패 후 바로 재시도 할 경우 내부를 초기화 시켜줌
  * 파라미터 : 없음
  * 리턴값 : 없음

ex)

    mSR.checkRetry();	

    m_waveView.clearWave();

    m_btnRetry.setVisibility(View.GONE);

    setStatus(SpeechRecognition.ST_INIT,0);

    mSR.startRecognition();


* checkNormalResult
  * 설명 : 음성인식 완료 후 일반 결과인지 외부 연동 필요한 것인지 확인해줌, true일 경우 외부 연동을 해주어야 한다
  * 파라미터 : 없음
  * 리턴값 : boolean

* getResultXML
  * 설명 : 음성인식 결과 XML 문자열을 돌려줌, 앱에서 XML을 파싱하여 첫번째 결과가 “NOISE”일 경우 잡음으로 인해 음성인식 결과 실패한 경우이며 재시도하거나 종료해야 함
  * 파라미터 : 없음
  * 리턴값 : byte[]

* getExternalExchangeURL
  * 설명 : 외부 연동 URL을 얻어온다
  * 파라미터 : 없음
  * 리턴값 : string

* stopVoiceTask
  * 설명 : 음성 전송 중지
  * 파라미터 : 없음
  * 리턴값 : 없음

* stopVoiceRecord
  * 설명 : 녹음 및 음성 전송 중지
  * 파라미터 : 없음
  * 리턴값 : 없음

ex)

     if(mSR.checkNormalResult() == true)	{

             //일반음성인식 결과

    		Byte[] pszResult  = mSR.getResultXML();

     ArrayList<String> resultArray  = parseResult(pszResult);
    		
    		if(resultArray != null){
    			m_arrayResult = new ArrayList<String>();

	    		for(int i = 0; i < resultArray.size(); i++)
	    		{

	    			m_arrayResult.add(resultArray.get(i));

	    		}
	    		
                    //첫번째 문자열이 “NOISE”일 경우 인식 실패

	    		if(m_arrayResult.get(0).compareTo("NOISE") == 0)
	    		{

	    			return;

	    		}

	    		else {

	    		}
    		}
    		
    	}else{
             //파싱된 결과를 이용해서 외부 연동 검색 
      	}


    //결과 XML 문자열 파싱
    private ArrayList<String> parseResult(byte[] pszResultString)
    {
		ArrayList<String> resultArray = null;
		resultArray = new ArrayList<String>();

    	String strResult = "";
    	
        int word_start_index = -1;
        int word_end_index = -1;
        int n_best_index = -1;
        int	n_best_str_len	= -1;

    	String strx = null;
    	if(pszResultString == null){
    		Log.d(TAG,"not result");
    		resultArray = null;
    		return resultArray;
    	}
    	
    	try {
			strx = new String(pszResultString,"KSC5601");
		} catch (UnsupportedEncodingException e) {
			e.printStackTrace();
			resultArray = null;
    		Log.d(TAG,"CONVERT ERROR");
    		return resultArray;
		}
		
		
        int return_index = strx.indexOf("<RETURN>");
        byte [] return_value =   new byte[10];
        
        if(return_index == -1){
    		resultArray = null;
    		strx = null;
    		Log.d(TAG,"not result1");
    		return resultArray;
        }
        	
        strx.getBytes(return_index+8,return_index+8+4 ,return_value, 0);
        String strreturnvalue = new String(return_value);
        Log.d("test", "result "+ strreturnvalue);
        
        if(strreturnvalue.contains("SUCC") == false)
        {
        	resultArray = null;
        	strx = null;
        	Log.d(TAG,"not result FAIL");
    		return resultArray;
        }
        
        return_value = null;
        
        int nbest_start_index = strx.indexOf("<NBEST>");
        int nbest_end_index = strx.indexOf("</NBEST>");

        if((nbest_start_index == -1) || (nbest_end_index == -1))
        {
    		resultArray = null;
    		strx = null;
    		Log.d(TAG,"not result2");
    		return resultArray;
        }
        
        byte [] nbest_value =   new byte[nbest_end_index- (nbest_start_index+7)];
        for(int i = 0; i < nbest_end_index- (nbest_start_index+7); i++)
        	nbest_value[i] = 0;

        strx.getBytes(nbest_start_index+7,nbest_end_index ,nbest_value, 0);
        String strnbestvalue = new String(nbest_value);
        Log.d("test", "nbest "+ strnbestvalue);
        nbest_value = null;
        Integer inbest = new Integer(strnbestvalue);
        
        for(int nbest_count = 1; nbest_count<= inbest; nbest_count++)
        {
            String strStartFindstring = "";
            String strEndFindString = "";
           	strStartFindstring = String.format("<NBEST_%02d>", nbest_count);
           	strEndFindString = String.format("</NBEST_%02d>", nbest_count);
           	n_best_index = strx.indexOf(strEndFindString);
           	n_best_str_len = strEndFindString.length();
           	int count_start_index = strx.indexOf("<COUNT>");
            int count_end_index = strx.indexOf("</COUNT>");

            if((count_start_index == -1) || (count_end_index == -1))
            {
        		resultArray = null;
        		strx = null;
        		Log.d(TAG,"not result3");
        		return resultArray;
            }
            
            byte [] count_value =   new byte[count_end_index- (count_start_index+7)];
            for(int i = 0; i < count_end_index- (count_start_index+7); i++)
            	count_value[i] = 0;
            
            strx.getBytes(count_start_index+7,count_end_index ,count_value, 0);
            String strcountvalue = new String(count_value);
            Log.d("test", "count "+ strcountvalue);
            count_value = null;
            Integer icount = new Integer(strcountvalue);
            
            strStartFindstring = null;
            strEndFindString = null;
            for(int i = 1; i <= icount; i++){
            	strStartFindstring = String.format("<WORD_%02d>", i);
            	strEndFindString = String.format("</WORD_%02d>", i);
            	Log.d("Word","strStartFindString "+ strStartFindstring + "strEndFindString "+ strEndFindString);
            	
                word_start_index = strx.indexOf(strStartFindstring);
                word_end_index = strx.indexOf(strEndFindString);
                if((word_start_index == -1) || (word_end_index == -1))
                {
            		resultArray = null;
            		strx = null;
            		Log.d(TAG,"not result4");
            		return resultArray;
                }
                char [] word_value =   new char[word_end_index- (word_start_index+strStartFindstring.length())];
                for(int j = 0; j < word_end_index- (word_start_index+strStartFindstring.length()); j++)
                	word_value[j] = 0;
                
                strx.getChars(word_start_index+strStartFindstring.length(),word_end_index ,word_value, 0);
                String strwordvalue = new String(word_value);
                Log.d("test", "word "+ strwordvalue);
                word_value = null;
                strStartFindstring = null;
                strEndFindString = null;
                strResult += strwordvalue;
            }

            String restring = strx.substring(n_best_index+n_best_str_len);
            strx = restring;
            resultArray.add(strResult);
            strResult="";
        }
        strx = null;
        return resultArray;
    }

3.2 이벤트 핸들러

음성인식이나 합성 중에는 진행상태 및 결과가 initialize함수 호출 시 전달한 이벤트 핸들러를 통해서 전달되며 메시지의 종류에 따라 적절한 처리를 해주어야 한다. 

ex) 

    Handler eventHandler = new Handler()
    {
    	@Override
    	public void handleMessage(Message msg) {
    		switch(msg.what)
    		{
		case NetworkASR.MESSAGE_SUCCESS_RECOGNIZE:
	    	        //인식 성공 -> Task 중지 후 결과 파싱
    			break;
    		case NetworkASR.MESSAGE_CONNECT_CANNOT:
			//서버 접속 실패 -> Task 중지
    			break;	
    		case NetworkASR.MESSAGE_FAILURE:
			//실패 -> Task 중지
			break;	    			
    		case NetworkASR.MESSAGE_READY_OK:
                       //서버접속 완료후 녹음이 시작됨
    			break;
    		case NetworkASR.MESSAGE_START_RECOGNIZE:
			//인식 시작됨
			break;
    		case NetworkASR.MESSAGE_FAILED_RECOGNIZE:
			//인식 실패됨
    			break;
    		case NetworkASR.MESSAGE_START_RECORD:
			//녹음이 시작됨 -> Task 중지
    			break;
    		case NetworkASR.MESSAGE_DISPLAY_WAVE:
			//파형을 그림
			break;    	
     }


## 3. 메시지

* NetworkASR.MESSAGE_CONNECT_CANNOT : 서버에 접속이 불가능하여 발생 -> 진행중인 Task를 중지시켜야 함
* NetworkASR.MESSAGE_READY_OK : 서버에 접속이 완료되어 음성 인식을 위한 녹음을 시작
* NetworkASR. MESSAGE_START_RECOGNIZE : 서버 측에서 음성 수신이 완료되고 음성 인식을 시작
* NetworkASR.MESSAGE_FAILED_RECOGNIZE : 서버 측에서 음성 수신이 완료되고 음성 인식이 실패
* NetworkASR.MESSAGE_SUCCESS_RECOGNIZE : 서버 측에서 음성 수신이 완료되고 음성 인식이 완료  -> 진행중인 Task를 중지시켜야 하고 결과를 파싱 해야함
* NetworkASR.MESSAGE_FAILURE : 동작중 발생하는 오류(네트웍 오류, 디바이스오류 등) 통보 -> 진행중인 Task를 중지시켜야 함
* NetworkASR.MESSAGE_START_RECORD : 음성녹음이 시작됨
* NetworkASR.MESSAGE_DISPLAY_WAVE : 파형을 그릴 수 있도록 음성데이터를 보내준다.
msg.getData().getByteArray("PCM") : 음성데이터 msg.arg1 :데이터의 크기. 음성데이터는 16비트 크기이며 short타입의 배열로 캐스팅하여 사용함


## 4. 상태값

* NetworkASR.UNKNOWN_STATUS : 노티 없이 종료 되었을 경우
* NetworkASR.CANT_CONNECT_STATUS : 서버 접속 실패
* NetworkASR.READY_STATUS : 서버 접속 후 녹음이 시작되었음
* NetworkASR.TIMEOUT_STATUS : 서버 접속 후 녹음이 진행되었으며 음성이 인식 안되어 타임아웃 발생
* NetworkASR.START_RECOG_STATUS : 서버 접속 후 녹음이 진행되었으며 음성이 검출되어 인식이 시작되었음
* NetworkASR.FAIL_RECOG_STATUS : 음성인식이 진행되었으며 결과가 실패임
* NetworkASR.FAILURE_STATUS : 음성인식이 진행되었으며 결과가 성공임
* NetworkASR.FAILURE_AUTH : 음성인식 인증이 실패임