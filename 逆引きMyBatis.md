# AUTO_INCREMENT で入れた値を INSERT 後にエンティティに戻したい
以下のように、`useGeneratedKeys` と `keyProperty` を指定する。
```
  <insert id="user" useGeneratedKeys="true" keyProperty="userId">
   INSERT INTO user (name) VALUES (#{name});
  </insert>
```
