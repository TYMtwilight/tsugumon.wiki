[ウェブで Cloud Storage を使用してファイルをダウンロードする](https://firebase.google.com/docs/storage/web/download-files)

参照は、Cloud Storage バケットのルートに子パスを付加して作成することも、Cloud Storage のオブジェクトを参照する既存の gs:// または **https:// URL から作成することもできます。**

```javascript
// Create a reference from an HTTPS URL
// Note that in the URL, characters are URL escaped!
const httpsReference = ref(storage, 'https://firebasestorage.googleapis.com/b/bucket/o/images%20stars.jpg');  
```