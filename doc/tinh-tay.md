# Tinh tay 13 x 11, W = 4
| cnt | mplier | mplier[0] | mcand     | acc truoc | acc sau   |
|-----|--------|-----------|-----------|-----------|-----------|
| 0   | 1011   | 1         | 0000 1101 | 0000 0000 | 0000 1101 |
| 1   | 0101   | 1         | 0001 1010 | 0000 1101 | 0010 0111 |
| 2   | 0010   | 0         | 0011 0100 | 0010 0111 | 0010 0111 |
| 3   | 0001   | 1         | 0110 1000 | 0010 0111 | 1000 1111 |
Ket qua p = 1000 1111 = 143
Cau 1: mcand dich trai 3 lan thanh 0110 1000 (104), can 8 bit; neu chi 4 bit se mat cac bit cao, con 1000 (8), ket qua sai.
Cau 2: cnt tu 0 den 3 can 2 bit; voi W = 16, cnt tu 0 den 15 can 4 bit (= log2 W).
## Doi chieu dang song 3 x 0x8001, W = 16
- Canh len nhan yeu cau (req_valid = req_ready = 1):  925 ns
- Canh len lam resp_valid len 1:                       1085 ns
- So canh clock giua hai thoi diem tren:              16
- Canh len nhan yeu cau ke tiep (phep nhan thu 7):    1105 ns
- acc khi cnt = 0, cnt = 1, cnt = 15:                  0x0  0x3  0x3
- p khi resp_valid = 1:                                0x18003
- Khop voi make trace tung chu ky? (co / khong):       co
