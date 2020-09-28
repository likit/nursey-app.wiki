## CORS Issue

This should only be done once, but just in case.

Reference: https://stackoverflow.com/questions/42039282/firebase-storage-cors-strange-behaviour

Run this command:

```
gsutil cors set cors.json gs://<your-cloud-storage-bucket>
```

