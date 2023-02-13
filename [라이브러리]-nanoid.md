## 사용 목적
- editableBlock의 고유 id 부여

## uuid vs nanoid
- 둘 다 비슷한 비트 수의 랜덤 id 생성 라이브러리 지만
nanoid의 패키지가 더 가볍다.


참고
<img width="896" alt="image" src="https://user-images.githubusercontent.com/96574345/218494076-2ca82035-f77b-4c6d-9222-959d9f31ae76.png">

## 사용
```
import { nanoid } from 'nanoid'
model.id = nanoid() //=> "V1StGXR8_Z5jdHi6B-myT"
```