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

![](https://user-images.githubusercontent.com/38639197/105434494-01854a00-5c9f-11eb-8b00-4c09d43cc000.png)

데이터 레이크를 구성하여 모든 데이터를 하둡 hdfs에 저장하고, 스파크를 통해서 전처리 후 전처리 된 데이터를 python 코드로 분석 및 모델링을 수행하였고, 스파크로 mysql에 filtering 된 데이터 저장 후 시각화 할 수 있도록 하였습니다.
※ 데이터 아키텍쳐 구축의 상세한 내용은 추후 github를 통해 공개하도록 하겠습니다.

### 2.1. 파이스파크 설치

현재 제출한 jupyter notebook에는 구축한 서버를 통하지 않고, 파이썬 코드를 이용하여 처리하는 방법을 제시하였습니다. 다만, size가 큰 '노선별 재차인원'의 데이터(52GB) 추출을 위해서 파이스파크를 사용하였습니다.
파이스파크 사용을 위해서 https://spark.apache.org/downloads.html 에서 스파크 설치가 필요합니다.(spark-2.4.6-bin-hadoop2.7.tgz를 사용하였습니다.)

**※ Windows에서 jupyter notebook으로 pyspark 사용하는 방법**

1. anaconda 설치
2. 스파크 설치 파일 압출 풀고 opt 경로 밑에 위치한다. 환경변수 home과 path 설정을 해줍니다.
  * SPARK_HOME C:\opt\spark-2.4.6-bin-hadoop2.7
  * path 변수 추가 C:\opt\spark-2.4.6-bin-hadoop2.7\bin C:\opt\spark-2.4.6-bin-hadoop2.7\sbin
3. cmd 관리자 실행 창에서 pyspark 입력하면 수행창 생성
4. 파이스파크의 home 설정(pyspark를 jupyter notebook과 연결해 주기 위한 목적)
  * PYSPARK_DRIVER_PYTHON ipython3
  * PYSPARK_DRIVER_PYTHON_OPTS notebook
5. 이후 cmd 관리자 실행 창에서 pyspark을 치면 jupyter notebook 이 open 됩니다.

## 3. 노선별 시간별 버스 혼잡도 예측 및 시각화

### 3.1. 배경

코로나의 확산을 피하기 위해 사람들간에 밀집하지 않는 것이 중요하다고 판단 됩니다. 이를 위해서 대중교통인 버스 재차 인원을 줄이는게 한가지 방법이 될 수 있다고 여겨졌습니다. 수요와 공급의 균형을 맞추기 위해, 버스 재차 인원이 몰리는 지역 및 시간에 버스 노선을 늘리고 배차 간격을 줄이는 방식으로 공급을 늘릴 수 있겠고, 버스 혼잡도를 예측하여 고객으로 하여금 버스가 혼잡한 시간대를 피해서 이용하도록 정보를 주는 방식으로 수요를 줄일 수 있겠습니다.
현재도 버스 정류장에 가면 정류장의 전광판에 '여유', '보통', '혼잡'과 같은 표시를 보신 적이 있으실 겁니다. 하지만 이는 바로 전 정류장에서 출발한 버스의 혼잡도만 확인할 수 있습니다. 저희는 1주일간의 전체 버스 노선의 혼잡도를 예측하여 좀 더 쾌적한 대중교통 이용이 가능하도록 하고자 합니다.

<pre>
<code>
Image.open('C:\\Users\\Song\\Pictures\\Bus Sign.png')
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105434652-51641100-5c9f-11eb-9d1f-75b618f4b487.png)

### 3.2. 시각화(Tableau) 설명

하단의 '시각화(Tableau) 설명' 참조

### 3.3. Prediction Code

하단의 'Prediction Code' 참조


## 4. 결론

이번 프로젝트를 통해서 '다량의 데이터를 어떻게 '효율적'으로 처리해야 하는지 방법에 대해 고민해보고, 태블로를 활용하여 다양한 Insight를 발견해보고자 하였습니다. 그리고 정확한 데이터 혼잡도를 예측해보고자 모델링을 해보았습니다.
특히, 모델링을 진행하면서 다양한 변수, 과적합 문제, 큰 데이터 사이즈, 불균형한 데이터 등 여러가지 고려해야할 사항들과 마주하게 되었습니다. 이러한 부분을 되도록이면 쉽게 접근해보고자 노력해보았습니다. 최종적으로 버스 혼잡도에 대한 예측 정확도 약 96%, 평균 재현율 약 86%로 만족할 만한 결과를 얻을 수 있었습니다.


## 5. 보완점

'교통데이터 거래소'에서 제공하는 '교통카드빅데이터'의 경우 2019년 1월부터 5월까지 2020년 1월부터 5월까지의 데이터만 제공하고 있습니다. 6월~12월까지의 데이터와 실시간 api를 제공한다면 더욱 정확한 예측 및 활용을 기대할 수 있겠습니다.


# 시각화(Tableau) 설명


***

## 1. 지역/시간별 승하차인원

분석내용 : 대표적인 상업지역인 중구, 종로구, 영등포구, 강남구 등 지역은 출근 시간에 하차 인원이 많고 퇴근시간에는 승차 인원이 많은 것으로 파악. 타 지역(구)에서 출근을 위해 상업지역으로 집중되는 현상으로 추정. 구로, 송파, 동대문, 서대문 지역은 거주와 상업이 모두 존재하는 지역으로 출/퇴근 시간대에 승/하차 분포가 거의 동일하게 발생됨. 대표적인 거주지역인 강서구, 은평구, 노원구, 중랑구에서는 출근 시간대 승차 인원이 많고 퇴근시간대에는 하차 인원이 많음.

DATA : 정류장별 이용량 (DM_STTNBY_USECNT_T)

Tableau Link 자세한 Tableau 내용은 Link로 확인 가능.


<pre>
<code>
IFrame('https://public.tableau.com/shared/4438BTT9J?:showVizHome=no&:embed=true', width = 1024, height = 576)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105434844-a142d800-5c9f-11eb-93be-b338ba8477aa.png)

## 2. 요일/시간별 승하차인원

분석내용 : 평일에는 출퇴근시간에 대중교통 이용 승/하차 인원이 집중되어 있으나 휴일에는 늦은 오전부터 저녁때까지 승/하차 인원이 상대적으로 많은 것으로 분석. 휴일중에서도 토요일 이용승객이 일요일에 비해 60% 이상 이용량이 많음.

DATA : 정류장별 이용량 (DM_STTNBY_USECNT_T)

Tableau Link 자세한 Tableau 내용은 Link로 확인 가능.

<pre>
<code>
IFrame('https://public.tableau.com/views/time_day_inout/sheet1?:showVizHome=no&:embed=true', width = 1024, height = 576)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105434915-c5061e00-5c9f-11eb-88f2-e941ac36b893.png)

## 3. 평일/휴일에 따른 시간별 재차인원

분석내용 : 평일은 재차인원이 출근/퇴근시간대 많은 경향이 보이나 휴일은 낮 시간대에 재차인원이 높은 것을 보임. 2019년에 비해 2020년은 COVID-19의 영향으로 대중교통(서울 간선 노선)의 이용량이 전반적으로 줄었음. 특히 COVID-19가 급격히 확산한 3월의 휴일 대중교통(서울 간선 노선) 재차인원은 급격하게 감소한 것으로 보임. 평일의 경우에는 출퇴근 인원이 많아 감소폭이 크지 않으나 휴일의 경우 불필요한 외출이 줄었으며, 외출 시 자기차량을 이용한 것으로 추정.

DATA : 노선별 재차인원 (DM_RUTBY_PASGR_T)

Tableau Link 자세한 Tableau 내용은 Link로 확인 가능.

<pre>
<code>
IFrame('https://public.tableau.com/views/day_holi_time/sheet0?:showVizHome=no&:embed=true', width = 1024, height = 576)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105435030-f2eb6280-5c9f-11eb-8494-1b59c46ff027.png)

<pre>
<code>
IFrame('https://public.tableau.com/views/day_holi_time_march/3?:showVizHome=no&:embed=true', width = 1024, height = 576)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105435097-0eef0400-5ca0-11eb-8232-01d9a79c65ea.png)

## 4. 지역별 통행인원(출발 / 도착)

분석내용 : 대중교통을 이용한 통행 인원은 대부분 동일 지역(구)에서 이동하며, 동일 지역을 제외하고는 인근 지역(구)에 통행 인원이 상대적으로 많이 분포되어 있음. 강남, 종로, 중구의 경우는 인근지역이 아니더라도 타 지역에서 유입되는 통행 인원이 원거리임에도 많음.

DATA : 교통카드 OD (DM_OD_TRCRD_T)


<pre>
<code>
IFrame('https://public.tableau.com/views/local_fst_project/1?:showVizHome=no&:embed=true', width = 1024, height = 576)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105435208-465db080-5ca0-11eb-888c-bdf50b0cd381.png)

# Predcition Code


***

## 1. 라이브러리 가져오기

### 1.1. 파이썬 용 라이브러리

<pre>
<code>
import os
import pandas as pd
import numpy as np
import random
import sklearn
from sklearn.preprocessing import LabelEncoder
import lightgbm as lgb
from workalendar.asia import SouthKorea # 한국의 공휴일, version : 1.1.1
import datetime
from datetime import date, timedelta

from sklearn.model_selection import KFold, StratifiedKFold, train_test_split, GroupKFold
from sklearn.metrics import confusion_matrix
import sklearn.metrics as metrics

import gc
import urllib.request, re
import xml.etree.ElementTree as ET
from imblearn.under_sampling import * # Scikit-Learn이 0.23 버젼 이상이어야 정상적으로 활용 가능
from imblearn.over_sampling import *

# 시각화
import matplotlib.pyplot as plt 
%matplotlib inline
import seaborn as sns 
from matplotlib import font_manager, rc
font_name = font_manager.FontProperties(fname="c:/Windows/Fonts/malgun.ttf").get_name()
rc('font', family=font_name)
palette = sns.color_palette('twilight') + sns.color_palette('bright')
</code>
</pre>

<pre>
<code>
# 주요 라이브러리 버젼
print('Pandas : %s'%(pd.__version__))
print('Numpy : %s'%(np.__version__))
print('Scikit-Learn : %s'%(sklearn.__version__))
!python --version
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


