This function use canvas to hug a image.<br>
![](https://cdn.discordapp.com/attachments/885884843374809118/966041085988180008/hug.png)<br>

## function arguments:
All arguments except the [imageURL](#imageURL) are optional but they can personalize the result!<br><br>

Example:  
```js
const image = await createSusImage(message.author.displayAvatarURL({format: 'png',size:64}), picPos = {x: 1, y: 45}, picRotation = 0);
```

[function arguments:](#function-arguments)
  * [imageURL](#imageURL)
  * [picPos](#picPos)
  * [picRotation](#picRotation)

### <ins>imageURL</ins>
**Name:** imageURL<br>
**Type:** String<br>
**Description:** URL of the image that should be turned into these eyes. I would recommend a size of 64x64

### <ins>picPos</ins>
**Name:** picPos<br>
**Type:** Object<br>
**Default:** ``{x: 1, y: 45}``

| Sub-Option | Type   | Description                                  | Default (value if you don't give any) |
| ---------- | ------ | -------------------------------------------- | ------------------------------------- |
| x          | Number | the x positon where the image will be added  | 1                                     |
| y          | Number | the y positon where the image will be added  | 45                                    |

### <ins>picRotation</ins>
**Name:** picRotation<br>
**Type:** Number<br>
**Description:** The rotation that the image will have<br>
**Default:** ``0``