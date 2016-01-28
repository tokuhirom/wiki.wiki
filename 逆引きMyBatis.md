# AUTO_INCREMENT で入れた値を INSERT 後にエンティティに戻したい
以下のように、`useGeneratedKeys` と `keyProperty` を指定する。
```
  <insert id="user" useGeneratedKeys="true" keyProperty="userId">
   INSERT INTO user (name) VALUES (#{name});
  </insert>
```

アノテーションの場合、`@Options` で指定可能。
```
public interface HelloMapper {
  @Insert("insert into tbl_hello (message) values(#{message})")
  @Options(useGeneratedKeys=true, keyProperty="id")
  int insert(String message);
}
```