Langkah pertama kita buang semua warna yang mendekati biru (warna LJU), kecuali warna hitam : 

`convert form_original.jpg -fuzz 50% -fill white -opaque "#3fe3ff" form.jpg`

Kemudian LJU yang sudah dibulati, discan dengan mode full color, kemudian lakukan langkah yang sama,  buang semua warna yang mendekati biru (warna LJU), kecuali warna hitam : 

`convert lju_test.jpg -fuzz 50% -fill white -opaque "#3fe3ff" lju_cleansed.jpg `

Coba kita debug, apakah proses alignment nya Ok ?

...
