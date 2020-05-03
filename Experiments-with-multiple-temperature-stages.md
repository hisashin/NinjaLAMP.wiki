NinjaLAMP supports thermal profiles with multiple temperature stages.

```
const int stagesCount = 3;
struct Stage stages[3] = {
  { 35.0, 20 * 1000 },
  { 45.0, 15 * 1000 },
  { 55.0, 0 },
};
```

![](https://raw.githubusercontent.com/hisashin/NinjaLAMP/master/images/multiple_stages.png)

