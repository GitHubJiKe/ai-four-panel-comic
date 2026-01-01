---
description: 自动化创作四格搞笑漫画
---

1. 先根据topic.md中的内容，调用funny-comic-script-creator rule创建脚本
2. 再调用tags-gererate rule根据上一步骤生成script文件中的内容，生成对应的tags
3. 然后调用nano-banana-pro-prompt-expert rule生成用于生图的prompt
4. 调用generate-comic-with-nano-banana rule将prompt转化为一张四格漫画，保存到本地