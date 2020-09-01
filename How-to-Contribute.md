# 이 프로젝트에 기여하는 법
1. 본 프로젝트 Repository를 Fork합니다.

2. 자신의 계정에 Fork된 프로젝트에서 로컬로 clone 합니다.
```
git clone https://github.com/{유저명}/dnd-mentee-3rd-6-repo.git
```

3. clone 된 자신의 로컬 Repository로 찾아갑니다.

4. 본 프로젝트의 Repository를 원격저장소 추가 합니다. 이름은 upstream으로 합니다. 참고로 내 계정에 fork한 원격저장소는 origin입니다.
```
git remote add upstream https://github.com/dnd-mentee-3rd/dnd-mentee-3rd-6-repo.git
```

5. 수정작업을 하고 커밋을 합니다
```
git add .
git commit -m "첫번째 수정"
```

6. 원격저장소로 Push하기 전에, 본 프로젝트에 업데이트가 있을수도 있습니다. 그래서 먼저 병합작업을 합니다. 먼저 업데이트를 반영하지 않고 PR을 한다면, 충돌이 일어나서 본 프로젝트에 수정사항을 반영하기 어렵습니다. Pull하고 충돌 파일이 나타난다면, 충돌이 발생한 파일들을 수정해서 다음단계로 진행하세요.
```
git pull upstream develop
```

7. 이제 자신의 fork한 원격저장소(origin)로 Push를 합니다.
```
git push origin develop
```

8. 자신의 원격저장소 github 페이지로 가서, Pull Request를 만듭니다. 이 때 목적지 브랜치가 develop인 것을 확인하시기 바랍니다.

9. 관리자가 Pull Request를 Merge하면, 성공적으로 코드가 본 프로젝트에 반영이 됩니다.