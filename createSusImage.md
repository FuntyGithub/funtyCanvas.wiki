This function is using canvas to make a sus image.<br>
![](https://cdn.discordapp.com/attachments/885884843374809118/965757439549009930/sus.png)<br>

## function arguments:
All arguments except the [imageURL](#imageURL) are optional but they can personalize the result!<br><br>

Example:  
```js
const image = await createSusImage(message.author.displayAvatarURL({format: 'png'}), size = {x: 128, y: 71});
```

[function arguments:](#function-arguments)
  * [imageURL](#imageURL)
  * [size](#size)
  * [bgColor](#bgColor)

### <ins>imageURL</ins>
**Name:** imageURL<br>
**Type:** String<br>
**Description:** URL of the image that should be turned into these eyes.

### <ins>size</ins>
**Name:** size<br>
**Type:** Object<br>
**Default:** ``{x: 128, y: 71}``

| Sub-Option | Type   | Description                                  | Default (value if you don't give any) |
| ---------- | ------ | -------------------------------------------- | ------------------------------------- |
| x          | Number | the width of the image, specified in pixels  | 128                                   |
| y          | Number | the height of the image, specified in pixels | 71                                    |

### <ins>bgColor</ins>
**Name:** bgColor <br>
**Type:** String<br>
**Description:** The background color of the image.<br>
**Default:** ``#000000`` (that means transparent)