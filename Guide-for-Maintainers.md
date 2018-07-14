**참고**: 이 글은 이 프로젝트의 maintainer들을 위한 글입니다.

# Issue tag
만약 `proposals` 이슈 중 수락이 되었다면 `accepted` tag를 달아주시길 바랍니다.
오직 토의를 통해 허락된 이슈만 달아주시길 바랍니다.

# Merge Pull Request
Pull Request를 Merge할 경우에는 간단한 Commit History를 위해 `Rebase Pull Request`로 Merge해주시길 바랍니다.
`Rebase Pull Request`는 fast-foward로 Merge가 됩니다.

하지만 unstable에서 master로 Merge할 경우에는 절대로 Pull Request를 통해서 하지 마시고 local에서 다음과 같은 과정으로 해주시길 바랍니다.
```
$ git checkout unstable
$ git pull origin unstable
$ git checkout master
$ git merge unstable
$ git push origin master
```

**주의**: **절대로** Pull Request가 conflict하다고 해도 바로 닫지 마세요. 우선은 보낸 사람에게 수정해달라고 요청을 해주시길 바랍니다.