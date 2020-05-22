Welcome to the AIND-VUI-Capstone wiki!
### Data Preparation and Preprocessing
```diff
diff --git a/flac_to_wav.sh b/flac_to_wav.sh
index 85c213b..0ef6338 100755
--- a/flac_to_wav.sh
+++ b/flac_to_wav.sh
@@ -4,5 +4,5 @@ find . -iname "*.flac" | wc
 
 for flacfile in `find . -iname "*.flac"`
 do
-    avconv -y -f flac -i $flacfile -ab 64k -ac 1 -ar 16000 -f wav "${flacfile%.*}.wav"
+    ffmpeg -y -f flac -i $flacfile -ab 64k -ac 1 -ar 16000 -f wav "${flacfile%.*}.wav"
 done

```
```
apt-get install ffmpeg
```
### For Jupyter-Notebook
```

pip install -r requirements.txt  // pip install h5py librosa opencv-python python-speech-features seaborn soundfile
apt-get install -y libsndfile1
```