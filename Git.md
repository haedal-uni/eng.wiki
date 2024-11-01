## 시작
```bash
git init
git remote rm origin
git remote add origin https://github.com/haedal-uni/eng.git
```

<br><br>

## branch 관리
기능 작성할 때마다 branch 생성 후 pr 완료되면 branch 삭제

```bash 
# branch 삭제
로컬 : git branch -d [branch명]
원격 : git push origin --delete [branch명]
```