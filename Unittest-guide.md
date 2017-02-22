### 테스트 방법
- 테스트용 서버를 띄운다. (유닛 테스트용 서버 포트는 `23233`으로 고정)

```
cd /path-to/server/src/app/
python api.py 23233 test
```

- 유닛테스트 코드를 실행한다.

```
cd /path-to/server/tests/
nosetests
# stdout을 찍고 싶으면
nosetests --nocapture
```

유닛테스트 코드 샘플: https://github.com/sicamp17-boramsangjo/server/blob/master/tests/test_appserver.py