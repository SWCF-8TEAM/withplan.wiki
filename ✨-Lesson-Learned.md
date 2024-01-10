# 📌git 캐시 문제

## 설명
.gitignore가 제대로 작동되지 않아서 ignore처리된 파일이 자꾸 changes에 나올때가 있습니다.

git의 캐시가 문제가 되는거라 아래 명령어로 캐시 내용을 전부 삭제후 다시 add All해서 커밋하시면 됩니다.

```
git rm -r --cached .
git add .
git commit -m "fixed untracked files"
```

참고하면 좋은 자료들
[.gitignore 가 작동하지 않을 때 대처법](https://jojoldu.tistory.com/307)