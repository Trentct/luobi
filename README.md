# 落笔 Luobi

带笔顺的手写简体字：6763 个字（GB 2312 全部汉字），每个字都记着有几笔、先写哪笔、笔怎么走，可以一笔一画地写出来。

**在线试：<https://luobi.trentct.com>**，打几个字，看它写出来。

![写一封信](images/letter.gif)

[English](#english)

## 从哪里来

字形改自[辰宇落雁体](https://github.com/Chenyu-otf/chenyuluoyan_thin) 2.0 Thin，原作者是 Wang, Li-Yu 和 Liu, Wei-Chen。感谢两位把这么好看的字开源出来。

这里是改过的版本，不是原作者发布的，也没有经过他们审定。字写得不对，请在这里提，不要去找原作者。

## 改了什么

1. **补字。** 原字体里有 4333 个，缺的 2430 个简体字是后来补的，名单在 [`data/added.txt`](data/added.txt)。大多用原字体里的偏旁拼成，拼不出来的笔画由 AI（Claude）照着原来的样子画。
2. **变成笔画。** 字体里存的是字的轮廓，没有笔画。先把每个字收成一条细线，再用程序把细线拆成一笔一笔，排好先后和方向。
3. **检查。** 用笔画把字重写一遍，和原来的字比，看有没有漏墨、多墨；再拿同一个偏旁在不同字里的写法互相比，差得多的重做。一部分常用字和查出来的错字，是一个一个改坐标的。

补字、程序和检查主要由 AI 完成，没有逐字经过人工校对。

判断先后时，参考过 [Make Me a Hanzi](https://github.com/skishore/makemeahanzi) 的笔顺。这里不包含它的文件，也没有把它的笔画坐标放进来。

## 怎么用

数据在 [`data/luobi.json`](data/luobi.json)，一行一个字：

```json
"一":[[[0.15,0.47],[0.52,0.44],[0.86,0.43]]]
```

（数字是示意。）

- 一个字是一组笔画，按笔顺排；一笔是一组点，按走笔的方向排。
- 一个字的格子是 1×1，左上角是 (0, 0)，y 向下。有些字会稍微写出格子。
- 点与点之间是直线，画之前把角切两次就圆润了，写法见 [`index.html`](index.html) 里的 `smooth`。
- 笔的粗细大约是格子的 4%。

在自己电脑上看演示：

```bash
python3 -m http.server 8000
```

然后打开 <http://localhost:8000>。

## 还有什么不足

- 只有汉字，没有标点、字母和繁体字。
- 有些笔画密的生僻字，笔顺可能不对，或者漏了一小笔。
- 字里有连笔，所以笔画数不一定和字典一样。不适合拿来教笔顺。
- 这是笔画数据，不是能直接装到电脑上的字体文件。

发现写错的字，欢迎提 issue，写上是哪个字、哪一笔就行。

## 许可

[SIL Open Font License 1.1](OFL.txt)，和原字体一样。可以免费使用、修改、放进自己的软件（收费的也行），但不能单独拿来卖；改过再发布，也要用同样的许可，并保留版权说明。

“辰宇落雁”和“Chenyuluoyan”是原字体保留的名字，改过的版本不能用它们当名字。

## English

Luobi (落笔, "pen to paper") is stroke-by-stroke handwriting data for 6,763 simplified Chinese characters, covering every hanzi in GB 2312. Each character is a list of strokes in writing order, and each stroke is a list of points in the direction the pen moves.

**Demo:** <https://luobi.trentct.com>

**Source.** The letterforms are adapted from [Chenyuluoyan](https://github.com/Chenyu-otf/chenyuluoyan_thin) 2.0 Thin by Wang, Li-Yu and Liu, Wei-Chen. This is a modified version. It is not published or endorsed by the original authors.

**Changes.** 2,430 characters missing from the original ([list](data/added.txt)) were added, mostly by combining components of the original font; strokes that could not be built that way were drawn by AI (Claude). Outlines were then thinned to centerlines and split into ordered strokes by a program. Most of this work was done by AI and has not been proofread character by character. [Make Me a Hanzi](https://github.com/skishore/makemeahanzi) was consulted for stroke order; none of its files or coordinates are included.

**Format.** [`data/luobi.json`](data/luobi.json) maps each character to `[stroke, …]`, where a stroke is `[[x, y], …]` in a 1×1 box with the origin at the top left and y pointing down. Some characters extend slightly past the box.

**Limits.** No punctuation, Latin letters or traditional characters. Some rare characters may have wrong or missing strokes. Strokes are often joined as in real handwriting, so do not use this to teach stroke order. This is data, not an installable font.

**License.** [SIL Open Font License 1.1](OFL.txt).
