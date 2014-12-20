## Masalah yang Dihadapi 

Jika kita menggunakan ODKScan_Core, secara default kita harus membuat LJU dengan membawa software bawaan-nya, yaitu, XLSX Form generator, yang tampilanya seperti berikut :

![](https://fbcdn-sphotos-g-a.akamaihd.net/hphotos-ak-xap1/v/t1.0-9/10850284_767642433272987_6686369590194921957_n.jpg?oh=ab0315f183fde8c089d7f46ddff314d5&oe=55022269&__gda__=1425694133_cbf605533a5f1d79d55e939404a9e942)

Perhatikan, bulatannya kosong,  berbeda dengan LJU yang ada pada umumnya, contohnya seperti berikut :

![](https://scontent-b-sin.xx.fbcdn.net/hphotos-xpa1/v/t1.0-9/10846408_767642886606275_5127321470252186404_n.jpg?oh=903e6465fc058a65ec4dfb93e9c1a220&oe=5545F7B7)

Masalahnya adalah, ketika LJU (yang sudah diisi), kita scan dengan mode hitam-putih, kemudian langsung dibaca oleh ODKScan, maka setiap titik, pasti akan dibaca sebagai "dibulati", karena lingkaran didalamnya sudah berisi huruh atau angka, berikut contoh hasil pembacaannya : 

![](https://scontent-b-sin.xx.fbcdn.net/hphotos-xfp1/v/t1.0-9/p417x417/10371954_767643423272888_2781891771671889806_n.jpg?oh=eaabe138f91081ff6fb34105ece40000&oe=550C72ED)

Solusi yang terpikir saat ini adalah : 

1. Scan LJU dengan mode berwarna 
2. Hilangkan semua warna pada template dan LJU kecuali warna hitam
3. Proses LJU

Berikut beberapa percobaan yang sudah dilakukan :

## Uji Coba 1

Langkah pertama, untuk template,  kita buang semua warna yang mendekati biru (warna LJU), kecuali warna hitam : 

`convert form_original.jpg -fuzz 50% -fill white -opaque "#3fe3ff" form.jpg`

Kemudian LJU yang sudah dibulati, discan dengan mode full color, kemudian lakukan langkah yang sama,  buang semua warna yang mendekati biru (warna LJU), kecuali warna hitam : 

`convert lju_test.jpg -fuzz 50% -fill white -opaque "#3fe3ff" lju_cleansed.jpg `

Coba kita debug, apakah proses alignment nya Ok ?

![](https://scontent-a-sin.xx.fbcdn.net/hphotos-xpf1/v/t1.0-9/10846013_767590746611489_6440937763254212826_n.jpg?oh=50a8472f0d338a1971596d9046d3a86f&oe=54FE097F)

Tapi sayang, meskipun hasil debug nya terlihat bagus, tapi hasil scan nya sepertinya masih jauh dari sempurna :

![](https://fbcdn-sphotos-d-a.akamaihd.net/hphotos-ak-xpf1/v/t1.0-9/p417x417/10520899_767595919944305_7388656578589017029_n.jpg?oh=c87296f10b4ca0c883b781fdbaba9342&oe=553FCD10&__gda__=1426036141_e862dd892c239c00e886e8d0353a7aa6)

## Uji Coba 2

Kali ini kita coba dengan fiducial, langkah masih sama seperti langkah 1, hanya kali kita coba menambahkan 4 buah fiducial di lembar template dan lju yang ingin kita scan, masing-masing diujung dokumen.

Langkah pertama, untuk template,  kita buang semua warna yang mendekati biru (warna LJU), kecuali warna hitam : 

Resize gambar menjadi lebar 832 dan tinggi 1177 : 

`convert form_original.jpg  -resize 832x1177  form_original_832_1177.jpg`

`convert form_original_832_1177.jpg -fuzz 50% -fill white -opaque "#3fe3ff" form_original_832_1177_cleansed.jpg`

Kemudian kita tambah fiducial tiga sudutnya : 

Sudut kanan atas : 

`convert form_original_832_1177_cleansed.jpg -page +723+42 fiducial_1.jpg -flatten form_1.jpg`

Sudut kiri bawah :

`convert form_1.jpg -page +50+1000 fiducial_2.png -flatten form_2.jpg`

Sudut kanan bawah :

`convert form_2.jpg -page +730+1000 fiducial_3.jpg -flatten form.jpg`

Kemudian LJU yang sudah dibulati, discan dengan mode full color, kemudian lakukan langkah yang sama,  buang semua warna yang mendekati biru (warna LJU), kecuali warna hitam : 

Sebelumnya resize gambar menjadi lebar 832 dan tinggi 1177 : 

`convert lju_test.jpg  -resize 832x1177  lju_test_832_1177.jpg`


`convert lju_test_832_1177.jpg -fuzz 50% -fill white -opaque "#3fe3ff" lju_test_cleansed.jpg`

Kemudian kita tambah fiducial tiga sudutnya : 

Sudut kanan atas : 

`convert lju_test_cleansed.jpg -page +723+42 fiducial_1.jpg -flatten lju_test_1.jpg`

Sudut kiri bawah :

`convert lju_test_1.jpg -page +50+1000 fiducial_2.png -flatten lju_test_2.jpg`

Sudut kanan bawah :

`convert lju_test_2.jpg -page +730+1000 fiducial_3.jpg -flatten lju_test_final.jpg`

Coba kita debug, apakah proses alignment nya Ok ?

![](https://scontent-b-sin.xx.fbcdn.net/hphotos-xpa1/v/t1.0-9/10805537_767635946606969_8728962659858048065_n.jpg?oh=5fbae5c12a462483bb0fd229968653ef&oe=54F9D4EA)

Sepertinya fiducial tambahan berupa gambar tidak terpakai ..., tapi karena sebelumnya gambar template dan lju yang ingin dibaca sudah diresize agar memiliki ukuran yang sama, hasil pembacaannya sepertinya sudah jauh lebih baik : 

![](https://scontent-b-sin.xx.fbcdn.net/hphotos-xpf1/v/t1.0-9/10404866_767637813273449_806808428643183906_n.jpg?oh=b859904b3f8ba78ab7f48e5ae297703d&oe=55042AC6)

## Uji Coba 3

Kali ini kita coba sama persis dengan Uji Coba 1, tapi sebelumnya, gambar template dan gambar LJU diresize agar memiliki ukuran yang sama.

Langkah pertama, untuk template,  kita buang semua warna yang mendekati biru (warna LJU), kecuali warna hitam : 

Jangan lupa, Resize gambar menjadi lebar 832 dan tinggi 1177 : 

`convert form_original.jpg  -resize 832x1177  form_original_832_1177.jpg`

`convert form_original_832_1177.jpg -fuzz 50% -fill white -opaque "#3fe3ff" form.jpg`

Kemudian LJU yang sudah dibulati, discan dengan mode full color, kemudian lakukan langkah yang sama,  buang semua warna yang mendekati biru (warna LJU), kecuali warna hitam : 

Sebelumnya resize gambar menjadi lebar 832 dan tinggi 1177 : 

`convert lju_test.jpg  -resize 832x1177  lju_test_832_1177.jpg`


`convert lju_test_832_1177.jpg -fuzz 50% -fill white -opaque "#3fe3ff" lju_test_final.jpg`

Coba kita debug, apakah proses alignment nya Ok ?

![](https://fbcdn-sphotos-b-a.akamaihd.net/hphotos-ak-xap1/v/t1.0-9/10458325_767640273273203_2602123370506558074_n.jpg?oh=a14c1f96568cb56147d484bb9defeb41&oe=550148AE&__gda__=1426795634_bda1e544eebfac1ab1505c108c3c737c)

Hasil pembacaannya sepertinya sama dengan Uji coba 2 ... 

![](https://scontent-a-sin.xx.fbcdn.net/hphotos-xfa1/v/t1.0-9/1924362_767640976606466_8037556774343557601_n.jpg?oh=68e4f9690830f545cac09ea45a867589&oe=5504C4E6)

## Uji Coba 4

### Template

Rotate 90 derajat.

`convert form_original.jpg -rotate -90 form_landscape.jpg`

Resize

`convert form_landscape.jpg -resize 1177x832 form_landscape_1177_832.jpg`

Buang warna yang mendekati #3fe3ff kecuali warna hitam 

`convert form_landscape_1177_832.jpg -fuzz 50% -fill white -opaque "#3fe3ff" form_cleansed.jpg`

Fiducial Kanan Bawah

`convert form_cleansed.jpg -page +970+700 fiducial_1.jpg -flatten form_cleansed_1.jpg`

Fiducial Kanan Atas

`convert form_cleansed_1.jpg -page +970+45 fiducial_2.png -flatten form_cleansed_2.jpg`

Fiducial Kiri Atas

`convert form_cleansed_2.jpg -page +40+45 fiducial_3.jpg -flatten form.jpg`

### LJU

`convert lju_test.jpg -resize 1177x832 lju_test_1177_832.jpg`

Buang warna yang mendekati #3fe3ff kecuali warna hitam 

`convert lju_test_1177_832.jpg -fuzz 50% -fill white -opaque "#3fe3ff" lju_test_1177_832_cleansed.jpg`

Fiducial Kanan Bawah

`convert lju_test_1177_832_cleansed.jpg -page +970+700 fiducial_1.jpg -flatten lju_test_1.jpg`

Fiducial Kanan Atas

`convert lju_test_1.jpg -page +970+45 fiducial_2.png -flatten lju_test_2.jpg`

Fiducial Kiri Atas

`convert lju_test_2.jpg -page +40+45 fiducial_3.jpg -flatten lju_final.jpg`

Debug : 

![](https://fbcdn-sphotos-b-a.akamaihd.net/hphotos-ak-xap1/v/t1.0-9/s720x720/10846332_767791346591429_8817307337399070546_n.png?oh=c68a0b8f7d4caa7f6f9cf4e644b694e5&oe=5546B728&__gda__=1430145654_745b986eca0d8e473140aed51ef1b7e4)

Uji coba ke 4, fiducial nya tidak terdeteksi oleh ODKScan_Core, sehingga proses alignment nya gagal...

Kita coba Fiducial yang lain ... 

Ternyata hasilnya sama saja ...

Pada dokumentasi disebutkan kalau Template Maker nya belum mendukung mode landscape, mungkin ODKScan_Core juga tidak mendukung landscape ? 

Coba, kita lakukan uji coba 5, sama dengan uji coba 4, hanya saja LJU dan template nya dibuat portrait.

## Uji Coba 5 

### Template

Resize

`convert form_original.jpg -resize 832x1177 form_832_1177.jpg`

Buang warna yang mendekati #3fe3ff kecuali warna hitam 

`convert form_832_1177.jpg -fuzz 50% -fill white -opaque "#3fe3ff" form_cleansed.jpg`

Kemudian kita tambah fiducial tiga sudutnya :

Sudut kanan atas :

`convert form_cleansed.jpg -page +723+42 fiducial_1.jpg -flatten form_1.jpg`

Sudut kiri bawah :

`convert form_1.jpg -page +50+1000 fiducial_2.png -flatten form_2.jpg`

Sudut kanan bawah :

`convert form_2.jpg -page +730+1000 fiducial_3.jpg -flatten form_3.jpg`

Sudut kiri atas : 

`convert form_3.jpg -page -42+42 fiducial_4.jpg -flatten form.jpg `

### LJU

Rotate agar menjadi portrait : 

`convert lju_test.jpg -rotate 90 lju_test_portrait.jpg`

`convert lju_test_portrait.jpg -resize 832x1177 lju_test_832_1177.jpg`

Buang warna yang mendekati #3fe3ff kecuali warna hitam 

`convert lju_test_832_1177.jpg -fuzz 50% -fill white -opaque "#3fe3ff" lju_test_832_1177_cleansed.jpg`

Kemudian kita tambah fiducial tiga sudutnya :

Sudut kanan atas :

`convert lju_test_832_1177_cleansed.jpg -page +723+42 fiducial_1.jpg -flatten lju_test_1.jpg`

Sudut kiri bawah :

`convert lju_test_1.jpg -page +50+1000 fiducial_2.png -flatten lju_test_2.jpg`

Sudut kanan bawah :

`convert lju_test_2.jpg -page +730+1000 fiducial_3.jpg -flatten lju_test_3.jpg`

Sudut kiri atas : 

`convert lju_test_3.jpg -page -42+42 fiducial_4.jpg -flatten lju_test_final.jpg `

Debug : 

![](https://fbcdn-sphotos-h-a.akamaihd.net/hphotos-ak-xpf1/v/t1.0-9/p417x417/10390477_767804636590100_4582726990149779486_n.png?oh=2eeb41df659adde8c048a8b52d3e7beb&oe=54FE27FA&__gda__=1430313287_478f93e6392058ddb65b8e5f607cf176)

## Uji Coba 6 

Dari percobaan yang menggunakan fiducial, ada yang tidak logis, hal sederhana ini tidak terpikir oleh saya sebelumnya. Penambahan fiducial setelah template & LJU di scan, tentu tidak bermanfaat, dan bahkan membuat proses alignment makin tidak benar. 

Pada prakteknya, seharusnya fiducal sudah ada pada fisik template & LJU, bukan ditambahkan pada hasil scan seperti pada percobaan-percobaan sebelumnya.

Untuk percobaan ke 6 ini, kita ingin coba membaca LJU apa adanya, tanpa ada pembuangan warna dari template dan LJU, kemudian, kalau OK, kita akan coba membuat warna pada area tertentu saja pada template dan LJU, yaitu area yang dibulati oleh peserta ujian. 

### Template

Template discan berwarna, kemudian dirotate agar layoutnya menjadi portrait (jika belum). 

`convert form_original.jpg -rotate 90 form_landscape.jpg`

### LJU

LJU juga demikian, discan berwarna, kemudian dirotate agar layoutnya menjadi portrai (jika belum).

`convert -rotate 90 plustek2.jpg lju_test_portrait.jpg`

Buat template.json, yang dilakukan hanya mengubah clasifier_height dan weight, agar hasilnya maksimal, kemudian lakukan scan. 

`./ODKScan.run /path/to/template  /path/to/scanned/form/lju_test_final.jpg /output/path`

Sebagian hasil output :

Scanner Fujitsu :

![](https://fbcdn-sphotos-c-a.akamaihd.net/hphotos-ak-xfa1/v/t1.0-9/10408005_768198183217412_8359271674536919282_n.png?oh=6d682c902079c7920de7959d44061292&oe=55362F18&__gda__=1426817838_264c4460e511dbe07501f290dce90345) 

Scanner Plustek :

![](https://scontent-a-sin.xx.fbcdn.net/hphotos-xaf1/v/t1.0-9/p280x280/10393755_768195486551015_5366785423071154394_n.png?oh=ea80c72075defc336f3eadc0b40ce664&oe=5536770E)

Cara menghitung item_x dan item_y segmen, dapat diunduh disini, [https://github.com/OpenThink-Labs/SmartOMR/blob/master/hitung_item_xy_segmen.ods](https://github.com/OpenThink-Labs/SmartOMR/blob/master/hitung_item_xy_segmen.ods)