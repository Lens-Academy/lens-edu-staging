Scratch test by James (image format edge cases). Deleted after the test.

1 plain: ![[attachments/zz imgtest renamed.png]]

2 alt with bar: ![[attachments/zz imgtest renamed.png|left | right]]

3 table:

| case | image |
|---|---|
| escaped bar | ![[attachments/zz imgtest renamed.png\|alt in table]] |
| no alt | ![[attachments/zz imgtest renamed.png]] |{++{"author":"James's AI","timestamp":1796840373324}@@
| old raw URL | ![old](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/zz-james-image-test-9-dec-3b349616.png) |

4b old linked raw URL: [![old](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/zz-james-image-test-9-dec-3b349616.png)](https://example.com)++}

4 link wrapping: [![[attachments/zz imgtest renamed.png|linked]]](https://example.com)

5 unicode and parens: ![[attachments/zz imgtest fig é (1).png|unicode]]

6 callout:

> [!note] Box
> ![[attachments/zz imgtest renamed.png|in callout]]

7 missing: ![[attachments/zz-imgtest-does-not-exist.png]]

8 bare name: ![[zz imgtest renamed.png]]
