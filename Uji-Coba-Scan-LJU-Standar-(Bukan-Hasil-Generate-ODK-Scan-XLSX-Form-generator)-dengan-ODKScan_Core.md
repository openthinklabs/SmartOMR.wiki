## Uji Coba 1

Langkah pertama kita buang semua warna yang mendekati biru (warna LJU), kecuali warna hitam : 

`convert form_original.jpg -fuzz 50% -fill white -opaque "#3fe3ff" form.jpg`

Kemudian LJU yang sudah dibulati, discan dengan mode full color, kemudian lakukan langkah yang sama,  buang semua warna yang mendekati biru (warna LJU), kecuali warna hitam : 

`convert lju_test.jpg -fuzz 50% -fill white -opaque "#3fe3ff" lju_cleansed.jpg `

Coba kita debug, apakah proses alignment nya Ok ?

![](https://scontent-a-sin.xx.fbcdn.net/hphotos-xpf1/v/t1.0-9/10846013_767590746611489_6440937763254212826_n.jpg?oh=50a8472f0d338a1971596d9046d3a86f&oe=54FE097F)



## Uji Coba 2
