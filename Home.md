## 정리 및 피드백
### 다크모드 대응코드 
**각 테마에 맞는 컬러 출력 방법**
```
Theme.of(context).textTheme
```

**플랫폼의 Brightness 확인 및 분기처리 방법**
```
MediaQuery.of(context).platformBrightness == Brightness.light
```
