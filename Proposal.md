//자세한 디자인이나 구조는 마지막에 보고 바꾸져 멤버 인포가 뒤로가는게 훨 나을거가튼데

## 1. The title

## 2. Member information & Role
<img id= "member role" src="https://user-images.githubusercontent.com/44569994/55574816-477ac200-5748-11e9-983c-de759449adc3.png" width="80%">

## 3. Brief description
Our application can save, share pictures with not only personal but also with many people by place and time.
## 4. Target
People who want to share memories.
## 5. [Content](https://github.com/kimjinkyum/MobileProejct/wiki/Content#content)
Click Content if you want see more 
## 6. Key features.

1. Map: When upload pictures in diary , automatically get place pictures is taken then colored that place.  

2. Convenience：You don't have to write the date and place to picture which is taken with place tag on, because it’s written automatically.
(need to write if It don't have place tag)

3. Share: Can set the number of people to share diary together.

4. Recall : Provides slide show feature to make you look back on your past memories.


## 7. Required technology for implementation

1. EXIF information(date, latitude, longitude) on photo : use ExifInterface class.
2. Get address information by using latitude, longitude : use Geocoding class (getFromLocation(), getAddressLine())
3. DB구축 : 사용자 정보(로그인, 다이어리(권한), 사진 정보)
4. 네트워크 : 일기 공유를 위한 서버-클라이언트 구조 네트워크 사용  
자바 소켓 라이브러리 사용



## 8. Timeline