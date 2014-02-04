Berikut adalah petunjuk pada halaman OMR Bulk Importer di TCExam : 

> With this form you can import in bulk test answers from scanned images of answer sheets. The image files must be located on a subfolder of the cache/OMR directory. The images containing the QR code must be named "OMR_[USRREG]_QR.png" where [USRREG] is the registration code of the user. The images containing the answers must be named "OMR_[USRREG]_A[X].png" where [X] is the sheet number. The images will be processed using Optical Mark Recognition (OMR) system to identify test data and user's answers. The OMR sheets must be fully scanned with full color range at 200DPI or more.

### Referensi

1. [TCExam Documentation, Functions to import test data from scanned OMR (Optical Mark Recognition) sheets.](http://www.tcexam.org/doc/code/tce__functions__omr_8php.html)

2. [ZBar bar code reader](http://zbar.sourceforge.net/)