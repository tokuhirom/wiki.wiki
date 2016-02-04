# あるスタブがある引数で呼ばれていることを確認したい
use verify()

# Inject real objects into private @Autowired fields
Use @Spy annotation.
```
@RunWith(MockitoJUnitRunner.class)
public class DemoTest {
    @Spy
    private SomeService service = new RealServiceImpl();

    @InjectMocks
    private Demo demo;

    /* ... */
}
```

http://stackoverflow.com/questions/20270391/mockito-inject-real-objects-into-private-autowired-fields
