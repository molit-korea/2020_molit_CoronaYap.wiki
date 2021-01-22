# 강원도를 지켜라!!!

## 한 눈에 보는 강원도 안전 지도


***

### 개요
국내 코로나바이러스가 확산된지 반년이 넘었습니다. 실내에서 밀접한 접촉이 일어날 수 있는 활동이나 외출은 최대한 자제하고, 손씻기, 기침예절 등 개인위생수칙을 지키면서 우리의 생활패턴이 바뀌게 되었습니다. 하지만 코로나19 해외 유입과 산발적 지역사회 감염 사례가 지속되면서 코로나19 확진자 수가 다시 급격하게 증가하는 추세를 보여 고강도 사회적 거리두기도 연장되었습니다. 또한, 여름 휴가철을 맞아 타지역 코로나19 확진자들의 방문에 추가 'n차 감염' 우려도 높아지고 있습니다. 그러므로 강원도의 위험지역 및 시설을 파악하여 이를 바탕으로 현재와 미래에 있을 전염병 상황을 대비하여 국민의 안전한 이동을 목표로 강원도 안전지도를 만들고자 하였습니다.

관련 기사(2020.07.13)


***

# 목차

**1.서론**

1.1 목표

1.2 문제인식

1.3 사용데이터

**2.본론**

2.1 강원도 코로나 확진자 데이터에 표시한 휴게소

2.2 코로나로 인한 철도선별 이용 증감그래프

2.3 코로나 확진자 현황과 강원도 모범업소 지도 표시

**3.결론**

3.1 활용 방안

3.2 보완점


***


## 1. 서론

## 1.1 목표

* 코로나의 종식과 함께 포스트 코로나 시대 도래에 대비하여 주의해야할 강원도 안전지도 만들기
* 안심 음식점과 휴게소의 안전한 이용을 위한 시각화
* 다중이용시설의 밀집을 분산시키기 위함

## 1.2 문제인식

* 강원도 코로나 확진자 급증
* 다중이용시설의 밀집 (음식점, 휴게소)


<pre>
<code>
# 필요한 패키지 install
!pip install folium
</code>
</pre>

<pre>
<code>
#필요한 라이브러리를 import
import pandas as pd
import numpy as np
from pandas import Series, DataFrame
from numpy import nan as NA
import matplotlib.pyplot as plt
import seaborn as sns
import matplotlib
import folium 
from folium import Choropleth, Circle, Marker
from folium.plugins import HeatMap, MarkerCluster
from pandas import DataFrame
from pandas import read_csv
from matplotlib import pyplot

%matplotlib inline 
</code>
</pre>

<pre>
<code>
#강원도 시군구별 인구
total = pd.read_csv('C:/Users/LJY/Desktop/data/2020_totalpeople.csv', encoding='euc-kr')

#그래프에 필요없는 "년도"부분을 필터를 사용하여 제거
kangwon = total.filter(['시군명', '세대수 (세대)', '인구 (명)',
                 '인구 남 (명)', '인구 여 (명)'])
kangwon
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105432089-478bdf00-5c9a-11eb-8aa2-84bc9d4b3e0e.png)


<pre>
<code>
#그래프에 표시될 항목에 index값을 부여
kangwon.index=['춘천시', '원주시', '강릉시', '동해시', '태백시',
          '속초시', '삼척시', '홍천군', '횡성군', '영월군',
          '평창군', '정선군', '철원군', '화천군', '양구군', '인제군',
          '고성군', '양양군']
kangwon
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105432145-64281700-5c9a-11eb-8a3c-3202dbba97a1.png)

<pre>
<code>
#그래프의 폰트값을 'Malgun Gothic'으로 설정
matplotlib.rcParams['font.family']='Malgun Gothic'
matplotlib.rcParams['axes.unicode_minus'] = False

#그래프의 사이즈 설정
plt.rcParams['figure.figsize'] = [10, 6]
</code>
</pre>

<pre>
<code>
#2019년 강원도 시군구별 세대,인구 수 그래프
kangwon.plot(kind='bar', rot=0)
plt.title("2019년 강원도 시군구별 세대,인구 수")
plt.xlabel("시군명")
plt.ylabel("인구수")
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105432206-802bb880-5c9a-11eb-8601-da88f294888f.png)

<pre>
<code>
#강원도 코로나 누적 확진 추이 데이터 
count= pd.read_csv("C:/Users/LJY/Desktop/data/Corona.csv", encoding='cp949')
count.shape
</code>
</pre>

(18, 2)

<pre>
<code>
#강원도 코로나 확진자 수
count
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105432242-a18ca480-5c9a-11eb-9d1b-5f1dbe28f80e.png)

<pre>
<code>
#강원도 시군구별 코로나 확진자 수 그래프
count.index=['강릉시', '고성', '동해시', '삼척시', '속초', '양구',
            '양양', '영월', '원주시', '인제', '정선군', '철원',
            '춘천시', '태백시', '평창', '홍천', '화천', '횡성']
count.plot(kind='bar', title="강원도 시군구별 코로나 확진자 수", rot=0, color='red')
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105432338-ced95280-5c9a-11eb-877e-d7dcc18ee5f5.png)

## 1.3 사용 데이터

[DACON 제공 데이터]

* [한국철도공사]여객 일별,역별 승하차 실적
* COVID-19_Region 데이터

[외부 데이터]

* [공공데이터 포털] 강원도_시군별 세대인구 통계 : https://www.data.go.kr/data/15050502/fileData.do

* [공공데이터 포털] 강원도_모범음식점 현황 :https://www.data.go.kr/data/15033691/fileData.do

* [농림축산식품 공공데이터 포털] 농림축산식품부_안심식당 정보 :https://www.data.go.kr/data/15061948/openapi.do

* [공공데이터 포털] 한국도로공사_휴게소정보 :https://www.data.go.kr/dataset/15001274/openapi.do

* [강원도청] 강원도내 코로나 확진자 수 현황(09.03ver) :https://www.provin.gangwon.kr/covid-19.html

## 2. 본론

강원도 지도를 시각화 한 후 코로나 확진자 데이터를 표시하였습니다.

## 2.1 강원도 코로나 확진자 데이터에 표시한 휴게소

<pre>
<code>
# 지역에 따른 확진자 수 누적 상황
person = pd.read_csv("C:/Users/LJY/Desktop/data/Region.csv", encoding='cp949')
person
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105432488-1069fd80-5c9b-11eb-95cd-0bbe331536cc.png)

<pre>
<code>
#지도 불러옴
map = folium.Map(location=[37.8304115,128.2260705], tiles='openstreetmap', zoom_start=7.5)


# 깅원도 시군구별 누적확진자수 추이에 따른 분류 : 0~10명 파란색 / 11~50 노란색 / 50명~ 빨간색
def color_circle(val):
    if val <= 10:
        return 'blue'
    elif val >= 11 and 50 >= val:
        return 'yellow'
    elif val > 50:
        return 'red'


for i in range(0,len(person)):
    Circle(
        location=[person.iloc[i]['도시 위도'], person.iloc[i]['도시 경도']],
        radius=10000,
        color=color_circle(person.iloc[i]['확진자 수 누적']), fill = True).add_to(map)
    
map 
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105432626-51faa880-5c9b-11eb-87bf-00e7aebdb43d.png)

<pre>
<code>
#강원도 지역 휴게소 현황
healing= pd.read_csv("C:/Users/LJY/Desktop/data/traffic.csv", encoding='cp949')  
healing.head(10)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105432719-866e6480-5c9b-11eb-9baa-e833ce43aeef.png)

<pre>
<code>
#휴게소 위도값 경도값에 따른 Marker 생성 
for idx, row in healing.iterrows():
    Marker([row['위도'], row['경도']]).add_to(map)
    
folium.Marker(location=[37.75797854, 128.806229],
tooltip="Gangneung").add_to(map)


folium.Marker(location=[37.7593047, 128.805682],
tooltip="Gangneung Daegwallyeong").add_to(map)


folium.Marker(location=[37.72235422, 128.851747],
tooltip="Gujeong Samcheok").add_to(map)


folium.Marker(location=[37.72268368, 128.853952],
tooltip="Gujeong Sokcho").add_to(map)


folium.Marker(location=[37.91627758, 128.286464],
tooltip="Naerincheon ").add_to(map)


folium.Marker(location=[37.60125241, 129.074487],
tooltip="Donghae Samcheok").add_to(map)


folium.Marker(location=[37.33539598, 127.8577852],
tooltip="Munmak Gangneung").add_to(map)


folium.Marker(location=[37.29780383, 127.8177166],
tooltip="Munmak Incheon").add_to(map)


folium.Marker(location=[37.61558344, 129.0599387],
tooltip="Okgye Sokcho").add_to(map)


folium.Marker(location=[37.43510935, 127.9295895],
tooltip="Wonju Busan").add_to(map)


folium.Marker(location=[37.43465339, 127.9312851],
tooltip="Wonju Chuncheon").add_to(map)


folium.Marker(location=[36.19979712, 128.0027541],
tooltip="Chuncheon Busan").add_to(map)


folium.Marker(location=[37.02230756, 127.8378779],
tooltip="Chiak Busan").add_to(map)


folium.Marker(location=[37.25390732, 128.0491398],
tooltip="Chiak Chuncheon").add_to(map)


folium.Marker(location=[37.60582137, 128.4530311],
tooltip="Pyeongchang Gangneung").add_to(map)


folium.Marker(location=[37.61030302, 128.4636228],
tooltip="Pyeongchang Incheon").add_to(map)


folium.Marker(location=[37.75862978, 128.0064206],
tooltip="Hongcheon Seoul").add_to(map)


folium.Marker(location=[37.75754634, 128.0034765],
tooltip="Hongcheon Yangyang").add_to(map)


folium.Marker(location=[37.71257828, 127.8277631],
tooltip="Hongcheon River").add_to(map)


folium.Marker(location=[37.46333026, 128.1344503],
tooltip="HoengSheng Gangneung").add_to(map)


folium.Marker(location=[37.46464534, 128.1350773],
tooltip="Hoeng Sheng Incheon").add_to(map)
    
    
#강원도 코로나 지도와 강원도 방면 휴게소 현황을 합친 지도
map
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105432801-b9185d00-5c9b-11eb-8f5a-fa63bc9a3e05.png)

## 2.2 코로나로 인한 철도선별 이용 증감그래프

국내 코로나 확진자가 추이에 따라 철도 이용률이 증감하였다.
관련기사(2020.04.17)

<pre>
<code>
#1월~5월 철도선별 승하차인원 현황을 불러옴
train = pd.read_csv("C:/Users/LJY/Desktop/data/ktx_all.csv", encoding='euc-kr')
train.index=['1', '2', '3', '4', '5']  
train
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105432880-dfd69380-5c9b-11eb-9b21-d9b67e9bddb1.png)

<pre>
<code>
# 선로별 승하차 인원 수
pyplot.rcParams["font.family"] = 'Malgun Gothic'
pyplot.rcParams["font.size"] = 17
pyplot.rcParams["figure.figsize"] = (20, 10)
train['경춘선춘천역 승차인원'].plot(color='#ff0000')
train['경춘선춘천역 하차인원'].plot(color='#ff9100')
train['KTX강릉역 승차인원'].plot(color='#fff700')
train['KTX강릉역 하차인원'].plot(color='#00ff08')
train['중앙선,강릉KTX 만종역 승차인원'].plot(color='#00ffe5')
train['중앙선,강릉KTX 만종역 하차인원'].plot(color='#00c3ff')
train['경춘선남춘천역 승차인원'].plot(color='#0400ff')
train['경춘선남춘천역 하차인원'].plot(color='#7b00ff')
train['중앙선원주역 승차인원'].plot(color='#ff00ee')
train['중앙선원주역 하차인원'].plot(color='#ff007b')
pyplot.grid()
pyplot.legend()
pyplot.title("1~5월 철도선별 승하차인원 현황")
pyplot.xlabel("월")
pyplot.ylabel("승하차인원 수")
pyplot.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105432944-fe3c8f00-5c9b-11eb-985b-7a5fe03789a0.png)

## 2.3 코로나 확진자 현황과 강원도 모범업소 지도 표시

<pre>
<code>
#강원도 모범 음식점 현황
food = pd.read_csv("C:/Users/LJY/Desktop/data/강원도_모범음식점 현황_20200811.csv", encoding = 'cp949')
food
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105433008-1f9d7b00-5c9c-11eb-9031-7e70de5f2f82.png)

<pre>
<code>
#코로나 확진자 현황과 강원도 모범업소 지도 표시
newmap = folium.Map(location=[37.8304115,128.2260705], tiles='Stamen Toner', zoom_start=9) 

for idx, row in food.iterrows():
    Circle([row['위도'], row['경도']], radius=50, fill= True).add_to(newmap)

    
def color_circle(val):
    if val <= 10:
        return 'blue'
    elif val >= 11 and 50 >= val:
        return 'yellow'
    elif val > 50:
        return 'red'


for i in range(0,len(person)):
    Circle(
        location=[person.iloc[i]['도시 위도'], person.iloc[i]['도시 경도']],
        radius=10000,
        color=color_circle(person.iloc[i]['확진자 수 누적']), fill = True).add_to(newmap)


newmap 
</code>
</pre>


![](https://user-images.githubusercontent.com/38639197/105433620-4dcf8a80-5c9d-11eb-9e8e-a08f280fc6bd.png)

<pre>
<code>
#강원도 모범음식점 데이터와 강원도 안심음식점에서 추출한 공통데이터 현황
safefood = pd.read_csv("C:/Users/LJY/Desktop/data/safefood.csv", encoding = 'cp949') 


testmap = folium.Map(location=[37.8304115,128.2260705], tiles='Stamen Toner', zoom_start=9)
for idx, row in safefood.iterrows():
    folium.Marker([row['위도'], row['경도']],icon=folium.Icon(color='green', icon='star')).add_to(testmap)

def color_circle(val):
    if val <= 10:
        return 'blue'
    elif val >= 11 and 50 >= val:
        return 'yellow'
    elif val > 50:
        return 'red'


for i in range(0,len(person)):
    Circle(
        location=[person.iloc[i]['도시 위도'], person.iloc[i]['도시 경도']],
        radius=10000,
        color=color_circle(person.iloc[i]['확진자 수 누적']), fill = True).add_to(testmap)    
    
   
    
testmap
# Marker : 강원도 안심업소와 강원도 모범업소 두 가지 요건을 모두 충족하는 업소
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105433672-6cce1c80-5c9d-11eb-97c1-cab8d391c2f2.png)

# 3. 결론

## 3.1 활용 방안

* SKT T-map 안심식당과 같은 사례를 모티브로 포스트코로나 시대의 안심휴게소나 안심상권같은 다중이용시설을 발전시키기 위한 발판이 되고자합니다. 또한, 대규모 집단감염에 대비한 국민의 안전한 이동에 도움이 될 것입니다.
관련기사

## 3.2 보완점
* 서울시에만 집중된 데이터로 인해 강원도 데이터 자료부족


***

본 저작물의 저작권은 Apache License v2.0을 따릅니다
