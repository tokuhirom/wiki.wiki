# @Rule ってなんや
```
@Rule
private HogeRule hogeRule = new HogeRule();
```

とかすると、HogeRule 内に setup/teardown 的なルールが書かれてて、よしなにやってくれる
