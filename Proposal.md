## 1. The title  

<img id="Title" src="https://user-images.githubusercontent.com/44569994/55638306-d7307700-5801-11e9-9ca9-042475674ae2.png"
width="80%">

## 2. Member information & Role
<img id= "member role" src="https://user-images.githubusercontent.com/44569994/55574816-477ac200-5748-11e9-983c-de759449adc3.png" width="80%">

## 3. Brief description
Our application can save, share pictures and diary. You can keep them as private ones, or share them with other people.  
And the diary works with map, making you easily scan where you have been before and what happened.  
This program also helps you to write your diary by automatically gathering metadata from the pictures.  
//before : Our application can save, share pictures and diary with not only personal but also with many people by place and time.
## 4. Target
People who want to write diary, who want to keep or share their memory by diary and pictures.
## 5. [Content](https://github.com/kimjinkyum/MobileProejct/wiki/Content#content)
Click Content if you want see more 
## 6. Key features
<img id="key features" src="https://user-images.githubusercontent.com/44569994/55636518-fc22eb00-57fd-11e9-9b05-1113909fc859.png" width="80%">
<br><br>

***

1. **Map of diary** : <br>When you upload pictures in diary, this program automatically identifies the picture's metadata and marks the location on the map.  

2. **Automatic identification of enclosed picture**：<br>You don't have to write the date and place of the picture which is taken with place tag on, because this program identifies the metadata of the picture and writes it automatically.  
(but you need to write them if it doesn't have any place tag)

3. **Diary sharing** : <br>You can set the list of people to share diary together.

4. **Versatility**: <br>You can use this program to simply keep your precious memory privately using convenient features of this program. However, you can also use this program for sharing your memory with your friends and family.

## 7. Required technology for implementation
1. Java programming language
2. XML for UI of the program
3. EXIF information(date, latitude, longitude) on photo : using ExifInterface class.
4. Getting address information by using latitude, longitude data : using Geocoding class (getFromLocation(), getAddressLine())
5. MySQL DB : stores user information (ID, PW, diary, authority, photo information, etc)   
6. JDBC : for merging java source code and DB
7. Network using java socket library for sharing diary (using server-client network)  



## 8. Timeline