# AUTO_INCREMENT で入れた値を INSERT 後にエンティティに戻したい

```
  <insert id="user" useGeneratedKeys="true" keyProperty="userId">
   INSERT INTO user (name) VALUES (#{name});
  </insert>
```
