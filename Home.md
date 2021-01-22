# 버스 혼잡도 예측 및 시각화를 통한 안전한 버스 승차


***

## 1. 개요

코로나가 장기화 되면서 국민의 안전을 위협받고 있는 상황입니다. 저희팀은 데이터 엔지니어링을 공부하고 있는 인원으로 구성되어 있으며, 데이터 사이즈가 큰 국토교통 데이터를 활용해보고자 이번에 대회에 참여하게 되었습니다. 그리하여 국토교통부에서 제공하는 방대한 데이터의 처리와, 이를 통해 어떻게 안전한 환경을 제공할 것인가라는 아이디어에 중점을 두고 프로젝트를 진행하였습니다. 조금이나마 도움이 되었으면 하는 바램입니다.

### 1.1. 분석 목적

* 교통데이터 거래소에서 제공하는 방대한 데이터 처리.
* 노선별 시간별 버스 혼잡도 예측 및 시각화.

### 1.2. 사용 데이터

* [한국교통안전공단]교통카드빅데이터(https://bigdata-transportation.kr/)
* 기상예보 데이터(https://data.kma.go.kr/)
* 공휴일 데이터(파이썬 라이브러리 workalendar)

## 2. 데이터 처리 아키텍쳐

'교통데이터 거래소'에서 제공하는 '교통카드빅데이터'는 압축을 모두 풀게 되면 약 1TB의 size를 가지고 있습니다. 그리고 저희가 그 중 중점적으로 사용한 '노선별 재차인원' 데이터만 해도 단일 파일이 약 52GB가 됩니다. 단일 PC에서 처리하는데 속도 및 가용성 면에서 용이하지 않습니다. 그리하여 저희팀은 아래와 같은 데이터 아키텍쳐를 구성하여 처리 및 분석하였습니다.


<pre>
<code>
from PIL import Image
from IPython.display import IFrame, HTML
Image.open('C:\\Users\\Song\\Pictures\\System Architecture.png')
</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

