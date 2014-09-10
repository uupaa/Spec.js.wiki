1. Audio(url)
2. Audio(arraybuffer)
3. Audio(blob)
4. WebAudio(arraybuffer)
5. WebAudio(blob)

## Local

MBP に簡易なHTTPDサーバに建ててアクセスした結果

|                          | 1   | 2   | 3     | 4   | 5   |
|--------------------------|-----|-----|-------|-----|-----|
| iOS 6.1                  |     |     |       | YES |     |
| iOS 7.1                  |     |     |       | YES | YES |
| iOS 8.0                  |     | YES | YES   | YES | YES |
| Nexus 7 (2012) Chrome 37 | YES |     | FUZZY | YES | YES |

## Remote

http://uupaa.net/issues/3/ の結果

|                          | 1   | 2   | 3     | 4   | 5   |
|--------------------------|-----|-----|-------|-----|-----|
| iOS 6.1                  | YES |     | FUZZY | YES |     |
| iOS 7.1                  | YES |     |       | YES | YES |
| iOS 8.0                  | YES |     |       | YES | YES |
| Nexus 7 (2012) Chrome 37 | YES |     | FUZZY | YES | YES |
