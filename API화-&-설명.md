# 설명

본 시스템은 한글로 작성된 문장을 한 가지 감정(행복, 슬픔, 화남, 평온)으로 분석하는 시스템입니다.<br> 한글로 된 문장을 오픈소스 한국어 처리기((Official Fork of twitter-korean-text))를 이용하여 정규화 한 후에,<br> 구글 번역 API를 이용하여 영어로 번역 합니다.<br> 번역된 문장을 토큰화 한 후, 각 단어들을 확장된 ANEW 사전에 적용할 수 있도록 원형으로 변형 합니다.<br> 그 후, 각 단어들을  확장된 ANEW 사전에 매칭 후, ANEW 사전의 arousal값과 valence 값의 평균 값을 이용하여 감정을 추출합니다.     본 시스템은 기존 감정어 사전인 ANEW 사전과, 가장 많이 쓰이는 한국어 단어 6000개와 특정 이모티콘(^^, ㅎㅎ 등)을 추가 하였고, Thayer 감정 모델을 이용 하였습니다.<br> 
또한, 본 시스템은 SNS 상의 많은 데이터를 분석하는 목적으로 제작하였기에, sentece.txt 파일에 여러 한글 문장을 저장하여 사용 할 수 있습니다.<br>
![](https://ifh.cc/g/P4AZ8.png)

## Step 1. 정규화
`CharSequence normalized = TwitterKoreanProcessorJava.normalize(testSentence);
                System.out.println("정규화: "+normalized);`
<br>
ex)(입니닼ㅋㅋ -> 입니다 ㅋㅋ, 샤릉해 -> 사랑해)<br>
할 일이 너무 많다…언제 다하지..걱정이닿…ㅠㅠㅠ ->
할 일이 너무 많다…언제 다하지..걱정이다…ㅠ

## Step 2. 번역
`String key=";`<br>
`GoogleAPI.setHttpReferrer("https://developers.google.com/console/help/new/");`
                <br>` GoogleAPI.setKey(key);`<br>
                ` String normalized2=normalized.toString();`  
                ` String translatedText = Translate.DEFAULT.execute(normalized2, Language.KOREAN, Language.ENGLISH);`
               `  System.out.println(translatedText);`

ex) 할 일이 너무 많다…언제 다하지..걱정이다…ㅠ ->Too much work to do ... When is it ... I'm worried


## Step 3. 토큰화


    while(st.hasMoreTokens()) {
                  //토큰화된 단어 배열에 넣기
                  testWord[i] = st.nextToken();
                  //특수문자제거
                  getSTRFilter(testWord[i]);      
                  i++;                  
                                    
               }              
                                    
              

ex)Too much work to do ... When is it ... I'm worried
-> Too/much/work//to/do/.../when/be/it/.../I/am/worried


## Step 4. 기본형 변환
     VerbLemmatizer VerbLemmatizer = new VerbLemmatizer();
                for (String wo : testWord ) {
                   testWord[k]=VerbLemmatizer.lemmatize(wo);    
                   System.out.println(testWord[k]);
                   k++;
                   }

ex) worried -> worry


## Step 5. ANEW 사전 매칭 및 수치 계산
` for(i=0; i<testWord.length; i++) {`<br>
                  `for(int r=0; r<word.length; r++) {`<br>
                     `for(int c=2; c<word[r].length; c++) {`<br>
                        `if(testWord[i].equalsIgnoreCase(word[r][c])) {`<br>
                           `System.out.println(word[r][c]);`<br>
                           `valance += Double.parseDouble(word[r][0]);`<br>
                           `arousal += Double.parseDouble(word[r][1]);`<br>
                           `count++;
                        }
                     }
                  }
               } `

전체 평균 결과 값을 이용하여, 감정 결과를 출력하고, 전체 test 문장 수 중 각 감정 결과의 수를 저장한다.
