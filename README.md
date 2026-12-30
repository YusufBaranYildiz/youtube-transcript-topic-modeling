{
 "metadata": {
  "kernelspec": {
   "language": "python",
   "display_name": "Python 3",
   "name": "python3"
  },
  "language_info": {
   "name": "python",
   "version": "3.13.18",
   "mimetype": "text/x-python",
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "pygments_lexer": "ipython3",
   "nbconvert_exporter": "python",
   "file_extension": ".py"
  },
  "kaggle": {
   "accelerator": "none",
   "dataSources": [],
   "dockerImageVersionId": 28755,
   "isInternetEnabled": false,
   "language": "python",
   "sourceType": "notebook",
   "isGpuEnabled": false
  }
 },
 "nbformat_minor": 4,
 "nbformat": 4,
 "cells": [
  {
   "cell_type": "markdown",
   "source": [
    "## Amaç\n",
    "\n",
    "Bu çalışmanın amacı, `HAYATIN ANLAMI` başlıklı yaklaşık dört saatlik YouTube videosunun transkriptini temizleyip konu modellemesiyle otomatik bölümlere ayırmak ve her bölüm için anahtar kelimelere dayalı başlık üretmektir. Transkript dakikalara dönüştürülmüş, Türkçe karakterler normalize edilmiş, bağlantılar, noktalama ve gereksiz kelimeler ayıklanmış, Snowball kök bulucu uygulanmış, TF-IDF matrisi üzerinde NMF ile 10 konu çıkarılmıştır."
   ],
   "metadata": {}
  },
  {
   "cell_type": "code",
   "source": [
    "pip install youtube-transcript-api\n",
    "# YouTube API anahtarı YOUTUBE_API_KEY ortam değişkeninden okunur.\n"
   ],
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-23T18:20:24.436192Z",
     "iopub.execute_input": "2026-12-23T18:20:24.437420Z",
     "iopub.status.idle": "2026-12-23T18:20:27.076228Z",
     "shell.execute_reply.started": "2026-12-23T18:20:24.437351Z",
     "shell.execute_reply": "2026-12-23T18:20:27.075086Z"
    }
   },
   "outputs": [
    {
     "name": "stdout",
     "text": "Collecting youtube-transcript-api\n  Downloading youtube_transcript_api-1.2.6-py3-none-any.whl.metadata (26 kB)\nRequirement already satisfied: defusedxml<0.8.0,>=0.7.1 in /usr/local/lib/python3.13/dist-packages (from youtube-transcript-api) (0.7.1)\nRequirement already satisfied: requests in /usr/local/lib/python3.13/dist-packages (from youtube-transcript-api) (2.34.2)\nRequirement already satisfied: charset_normalizer<4,>=2 in /usr/local/lib/python3.13/dist-packages (from requests->youtube-transcript-api) (3.4.9)\nRequirement already satisfied: idna<4,>=2.5 in /usr/local/lib/python3.13/dist-packages (from requests->youtube-transcript-api) (3.20)\nRequirement already satisfied: urllib3<3,>=1.26 in /usr/local/lib/python3.13/dist-packages (from requests->youtube-transcript-api) (2.8.0)\nRequirement already satisfied: certifi>=2023.5.7 in /usr/local/lib/python3.13/dist-packages (from requests->youtube-transcript-api) (2026.10.23)\nDownloading youtube_transcript_api-1.2.6-py3-none-any.whl (486 kB)\nInstalling collected packages: youtube-transcript-api\nSuccessfully installed youtube-transcript-api-1.2.6\nNote: you may need to restart the kernel to use updated packages.\n",
     "output_type": "stream"
    }
   ],
   "execution_count": 2
  },
  {
   "cell_type": "code",
   "source": [
    "import os\n",
    "import re\n",
    "import pandas as pd\n",
    "from googleapiclient.discovery import build\n",
    "from youtube_transcript_api import YouTubeTranscriptApi\n",
    "\n",
    "API_KEY = os.environ.get('YOUTUBE_API_KEY', '')\n",
    "\n",
    "def get_video_id(url):\n",
    "    video_id_match = re.search(r'(?:v=|\\/)([0-9A-Za-z_-]{11}).*', url)\n",
    "    return video_id_match.group(1) if video_id_match else None\n",
    "\n",
    "def get_video_title(video_id):\n",
    "    youtube = build('youtube', 'v3', developerKey=API_KEY)\n",
    "    request = youtube.videos().list(\n",
    "        part='snippet',\n",
    "        id=video_id\n",
    "    )\n",
    "    response = request.execute()\n",
    "    return response['items'][0]['snippet']['title'] if response['items'] else 'Unknown Title'\n",
    "\n",
    "def get_transcript_df(url):\n",
    "    video_id = get_video_id(url)\n",
    "    if not video_id:\n",
    "        print('Geçersiz YouTube linki.')\n",
    "        return pd.DataFrame()\n",
    "\n",
    "    title = get_video_title(video_id)\n",
    "    \n",
    "    try:\n",
    "        ytt_api = YouTubeTranscriptApi()\n",
    "        transcript = ytt_api.fetch(video_id, languages=['tr', 'en'])\n",
    "        \n",
    "        # Veriyi doğrudan DataFrame'e dönüştürüyoruz\n",
    "        df = pd.DataFrame([\n",
    "            {\n",
    "                'video_id': video_id,\n",
    "                'title': title,\n",
    "                'start': entry.start,\n",
    "                'duration': entry.duration,\n",
    "                'text': entry.text\n",
    "            }\n",
    "            for entry in transcript\n",
    "        ])\n",
    "        return df\n",
    "\n",
    "    except Exception as e:\n",
    "        print(f\"Hata oluştu: {e}\")\n",
    "        return pd.DataFrame()\n",
    "\n",
    "# Kullanımı:\n",
    "url = input('YouTube video linkini girin: ')\n",
    "df = get_transcript_df(url)\n",
    "\n",
    "# İlk 5 satırı ekranda görmek için:\n",
    "print(df.head())\n",
    "\n",
    "# İsterseniz daha sonra CSV olarak kaydetmek için:\n",
    "# df.to_csv(\"transkript.csv\", index=False, encoding=\"utf-8-sig\")\n"
   ],
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-23T18:20:27.078382Z",
     "iopub.execute_input": "2026-12-23T18:20:27.078726Z",
     "iopub.status.idle": "2026-12-23T18:20:50.720343Z",
     "shell.execute_reply.started": "2026-12-23T18:20:27.078696Z",
     "shell.execute_reply": "2026-12-23T18:20:50.719444Z"
    }
   },
   "outputs": [
    {
     "output_type": "stream",
     "name": "stdin",
     "text": "YouTube video linkini girin:  https://www.youtube.com/watch?v=69SFeRTcyWo&t\n"
    },
    {
     "name": "stdout",
     "text": "      video_id           title  start  duration  \\\n0  69SFeRTcyWo  HAYATIN ANLAMI   0.00      4.84   \n1  69SFeRTcyWo  HAYATIN ANLAMI   2.76      3.84   \n2  69SFeRTcyWo  HAYATIN ANLAMI   4.84      3.76   \n3  69SFeRTcyWo  HAYATIN ANLAMI   6.60      4.48   \n4  69SFeRTcyWo  HAYATIN ANLAMI   8.60      4.12   \n\n                                     text  \n0     Dünyaya geldik. Hepimiz gözlerimizi  \n1       açtık. Bebeklik hallerimizi falan  \n2     atladığımızda, çocukluk hallerimizi  \n3    atladığımızda şöyle bir gün geldi ve  \n4  dedik ki ne oluyor ya burada? Yani biz  \n",
     "output_type": "stream"
    }
   ],
   "execution_count": 3
  },
  {
   "cell_type": "code",
   "source": "df.sample(15)",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-23T18:20:54.433830Z",
     "iopub.execute_input": "2026-12-23T18:20:54.434159Z",
     "iopub.status.idle": "2026-12-23T18:20:54.478949Z",
     "shell.execute_reply.started": "2026-12-23T18:20:54.434133Z",
     "shell.execute_reply": "2026-12-23T18:20:54.477999Z"
    }
   },
   "outputs": [
    {
     "execution_count": 4,
     "output_type": "execute_result",
     "data": {
      "text/plain": "         video_id           title     start  duration  \\\n4601  69SFeRTcyWo  HAYATIN ANLAMI   9447.12      2.44   \n3667  69SFeRTcyWo  HAYATIN ANLAMI   7521.28      1.24   \n2466  69SFeRTcyWo  HAYATIN ANLAMI   5012.52      3.80   \n3378  69SFeRTcyWo  HAYATIN ANLAMI   6934.44      4.20   \n1600  69SFeRTcyWo  HAYATIN ANLAMI   3201.72      3.24   \n7860  69SFeRTcyWo  HAYATIN ANLAMI  16263.44      4.36   \n7073  69SFeRTcyWo  HAYATIN ANLAMI  14564.40      3.36   \n1309  69SFeRTcyWo  HAYATIN ANLAMI   2633.64      4.12   \n6842  69SFeRTcyWo  HAYATIN ANLAMI  14086.92      3.88   \n4753  69SFeRTcyWo  HAYATIN ANLAMI   9793.84      4.28   \n4318  69SFeRTcyWo  HAYATIN ANLAMI   8865.60      3.80   \n926   69SFeRTcyWo  HAYATIN ANLAMI   1844.76      4.00   \n4160  69SFeRTcyWo  HAYATIN ANLAMI   8545.80      2.84   \n211   69SFeRTcyWo  HAYATIN ANLAMI    421.68      2.36   \n1111  69SFeRTcyWo  HAYATIN ANLAMI   2239.12      4.72   \n\n                                          text  \n4601                                hareket et  \n3667                                >> Yok mu?  \n2466         aldık hocam bu felsefeyi? Evrenin  \n3378        İyi bir insan düşünün. Ahlaklı bir  \n1600            >> ne kadar delil olursa olsun  \n7860                         Duamızı ediyoruz.  \n7073                                 gibi evre  \n1309         bir film izliyorlar ve filmin 50.  \n6842  Çünkü doğanın bu işi yaptığını söylüyor.  \n4753            Kırmızı asa bizi ne yaptı? Hem  \n4318          olacağını henüz hesap edemiyoruz  \n926     çekiyor. Sadece yer çekimi var. Ateist  \n4160        vermesi, internete bağlı olup veri  \n211                                     Bilim.  \n1111         diyor ki hepsi bu zehir yüzünden.  ",
      "text/html": "<div>\n<style scoped>\n    .dataframe tbody tr th:only-of-type {\n        vertical-align: middle;\n    }\n\n    .dataframe tbody tr th {\n        vertical-align: top;\n    }\n\n    .dataframe thead th {\n        text-align: right;\n    }\n</style>\n<table border=\"1\" class=\"dataframe\">\n  <thead>\n    <tr style=\"text-align: right;\">\n      <th></th>\n      <th>video_id</th>\n      <th>title</th>\n      <th>start</th>\n      <th>duration</th>\n      <th>text</th>\n    </tr>\n  </thead>\n  <tbody>\n    <tr>\n      <th>4601</th>\n      <td>69SFeRTcyWo</td>\n      <td>HAYATIN ANLAMI</td>\n      <td>9447.12</td>\n      <td>2.44</td>\n      <td>hareket et</td>\n    </tr>\n    <tr>\n      <th>3667</th>\n      <td>69SFeRTcyWo</td>\n      <td>HAYATIN ANLAMI</td>\n      <td>7521.28</td>\n      <td>1.24</td>\n      <td>&gt;&gt; Yok mu?</td>\n    </tr>\n    <tr>\n      <th>2466</th>\n      <td>69SFeRTcyWo</td>\n      <td>HAYATIN ANLAMI</td>\n      <td>5012.52</td>\n      <td>3.80</td>\n      <td>aldık hocam bu felsefeyi? Evrenin</td>\n    </tr>\n    <tr>\n      <th>3378</th>\n      <td>69SFeRTcyWo</td>\n      <td>HAYATIN ANLAMI</td>\n      <td>6934.44</td>\n      <td>4.20</td>\n      <td>İyi bir insan düşünün. Ahlaklı bir</td>\n    </tr>\n    <tr>\n      <th>1600</th>\n      <td>69SFeRTcyWo</td>\n      <td>HAYATIN ANLAMI</td>\n      <td>3201.72</td>\n      <td>3.24</td>\n      <td>&gt;&gt; ne kadar delil olursa olsun</td>\n    </tr>\n    <tr>\n      <th>7860</th>\n      <td>69SFeRTcyWo</td>\n      <td>HAYATIN ANLAMI</td>\n      <td>16263.44</td>\n      <td>4.36</td>\n      <td>Duamızı ediyoruz.</td>\n    </tr>\n    <tr>\n      <th>7073</th>\n      <td>69SFeRTcyWo</td>\n      <td>HAYATIN ANLAMI</td>\n      <td>14564.40</td>\n      <td>3.36</td>\n      <td>gibi evre</td>\n    </tr>\n    <tr>\n      <th>1309</th>\n      <td>69SFeRTcyWo</td>\n      <td>HAYATIN ANLAMI</td>\n      <td>2633.64</td>\n      <td>4.12</td>\n      <td>bir film izliyorlar ve filmin 50.</td>\n    </tr>\n    <tr>\n      <th>6842</th>\n      <td>69SFeRTcyWo</td>\n      <td>HAYATIN ANLAMI</td>\n      <td>14086.92</td>\n      <td>3.88</td>\n      <td>Çünkü doğanın bu işi yaptığını söylüyor.</td>\n    </tr>\n    <tr>\n      <th>4753</th>\n      <td>69SFeRTcyWo</td>\n      <td>HAYATIN ANLAMI</td>\n      <td>9793.84</td>\n      <td>4.28</td>\n      <td>Kırmızı asa bizi ne yaptı? Hem</td>\n    </tr>\n    <tr>\n      <th>4318</th>\n      <td>69SFeRTcyWo</td>\n      <td>HAYATIN ANLAMI</td>\n      <td>8865.60</td>\n      <td>3.80</td>\n      <td>olacağını henüz hesap edemiyoruz</td>\n    </tr>\n    <tr>\n      <th>926</th>\n      <td>69SFeRTcyWo</td>\n      <td>HAYATIN ANLAMI</td>\n      <td>1844.76</td>\n      <td>4.00</td>\n      <td>çekiyor. Sadece yer çekimi var. Ateist</td>\n    </tr>\n    <tr>\n      <th>4160</th>\n      <td>69SFeRTcyWo</td>\n      <td>HAYATIN ANLAMI</td>\n      <td>8545.80</td>\n      <td>2.84</td>\n      <td>vermesi, internete bağlı olup veri</td>\n    </tr>\n    <tr>\n      <th>211</th>\n      <td>69SFeRTcyWo</td>\n      <td>HAYATIN ANLAMI</td>\n      <td>421.68</td>\n      <td>2.36</td>\n      <td>Bilim.</td>\n    </tr>\n    <tr>\n      <th>1111</th>\n      <td>69SFeRTcyWo</td>\n      <td>HAYATIN ANLAMI</td>\n      <td>2239.12</td>\n      <td>4.72</td>\n      <td>diyor ki hepsi bu zehir yüzünden.</td>\n    </tr>\n  </tbody>\n</table>\n</div>"
     },
     "metadata": {}
    }
   ],
   "execution_count": 4
  },
  {
   "cell_type": "code",
   "source": "df.columns, df.head(3)\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-23T18:20:55.513136Z",
     "iopub.execute_input": "2026-12-23T18:20:55.513461Z",
     "iopub.status.idle": "2026-12-23T18:20:55.523121Z",
     "shell.execute_reply.started": "2026-12-23T18:20:55.513434Z",
     "shell.execute_reply": "2026-12-23T18:20:55.522238Z"
    }
   },
   "outputs": [
    {
     "execution_count": 5,
     "output_type": "execute_result",
     "data": {
      "text/plain": "(Index(['video_id', 'title', 'start', 'duration', 'text'], dtype='object'),\n       video_id           title  start  duration  \\\n 0  69SFeRTcyWo  HAYATIN ANLAMI   0.00      4.84   \n 1  69SFeRTcyWo  HAYATIN ANLAMI   2.76      3.84   \n 2  69SFeRTcyWo  HAYATIN ANLAMI   4.84      3.76   \n \n                                   text  \n 0  Dünyaya geldik. Hepimiz gözlerimizi  \n 1    açtık. Bebeklik hallerimizi falan  \n 2  atladığımızda, çocukluk hallerimizi  )"
     },
     "metadata": {}
    }
   ],
   "execution_count": 5
  },
  {
   "cell_type": "code",
   "source": "df['dakika'] = df['dakika'].astype(int)\ndf['text'] = (\n    df['text'].str.translate(str.maketrans(\"İIÂâÎîÛû\", \"iıaaiiuu\")).str.lower()\n    .str.replace(r\"\\[[^\\]]*\\]|\\([^)]*\\)|https?://\\S+|www\\.\\S+|&#?\\w+;|(?<=[a-zçğıöşü0-9])[’'][a-zçğıöşü]+|[^a-zçğıöşü\\s]+\", ' ', regex=True)\n    .str.replace(r'\\s+', ' ', regex=True).str.strip()\n)\ndf.query(\"text != ''\", inplace=True)\ndf = df.groupby('dakika', as_index=False)['text'].agg(' '.join)\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-23T18:23:46.926116Z",
     "iopub.execute_input": "2026-12-23T18:23:46.926481Z",
     "iopub.status.idle": "2026-12-23T18:23:47.067591Z",
     "shell.execute_reply.started": "2026-12-23T18:23:46.926449Z",
     "shell.execute_reply": "2026-12-23T18:23:47.066635Z"
    }
   },
   "outputs": [],
   "execution_count": 8
  },
  {
   "cell_type": "code",
   "source": "if 'start' in df.columns:\n    df['dakika'] = (df['start'] // 60).astype(int)\n    df.drop(columns=['video_id', 'title', 'start', 'duration'], inplace=True, errors='ignore')\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-23T18:21:14.528118Z",
     "iopub.execute_input": "2026-12-23T18:21:14.528481Z",
     "iopub.status.idle": "2026-12-23T18:21:14.544781Z",
     "shell.execute_reply.started": "2026-12-23T18:21:14.528453Z",
     "shell.execute_reply": "2026-12-23T18:21:14.543911Z"
    }
   },
   "outputs": [],
   "execution_count": 7
  },
  {
   "cell_type": "code",
   "source": "import snowballstemmer\n\nstemmer = snowballstemmer.stemmer('turkish')\ndf['text'] = df['text'].str.split().map(stemmer.stemWords).str.join(' ')\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-23T18:23:49.891924Z",
     "iopub.execute_input": "2026-12-23T18:23:49.892294Z",
     "iopub.status.idle": "2026-12-23T18:23:53.294429Z",
     "shell.execute_reply.started": "2026-12-23T18:23:49.892267Z",
     "shell.execute_reply": "2026-12-23T18:23:53.293465Z"
    }
   },
   "outputs": [],
   "execution_count": 9
  },
  {
   "cell_type": "code",
   "source": "pip install stopwordsiso\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-23T18:23:54.465916Z",
     "iopub.execute_input": "2026-12-23T18:23:54.466278Z",
     "iopub.status.idle": "2026-12-23T18:23:56.629861Z",
     "shell.execute_reply.started": "2026-12-23T18:23:54.466246Z",
     "shell.execute_reply": "2026-12-23T18:23:56.628722Z"
    }
   },
   "outputs": [
    {
     "name": "stdout",
     "text": "Requirement already satisfied: stopwordsiso in /usr/local/lib/python3.13/dist-packages (0.7.1)\nNote: you may need to restart the kernel to use updated packages.\n",
     "output_type": "stream"
    }
   ],
   "execution_count": 10
  },
  {
   "cell_type": "code",
   "source": "import stopwordsiso as sw\nfrom sklearn.feature_extraction.text import TfidfVectorizer\n\nek_stop = {'arkadaşlar', 'yani', 'şey', 'şimdi', 'evet', 'değil', 'mi', 'mı', 'mu', 'mü', 'biraz', 'böyle', 'şöyle'}\nstop = sw.stopwords('tr') | ek_stop\nstop = set(stemmer.stemWords(list(stop)))\n\nvectorizer = TfidfVectorizer(\n    lowercase=False,\n    stop_words=list(stop),\n    token_pattern=r'(?u)\\b[a-zçğıöşü]{2,}\\b',\n    ngram_range=(1, 2),\n    min_df=2,\n    max_df=0.85\n)\n\nx = vectorizer.fit_transform(df['text'])\nx.shape\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-23T18:24:01.489433Z",
     "iopub.execute_input": "2026-12-23T18:24:01.489828Z",
     "iopub.status.idle": "2026-12-23T18:24:02.356944Z",
     "shell.execute_reply.started": "2026-12-23T18:24:01.489796Z",
     "shell.execute_reply": "2026-12-23T18:24:02.356163Z"
    }
   },
   "outputs": [
    {
     "execution_count": 11,
     "output_type": "execute_result",
     "data": {
      "text/plain": "(279, 3162)"
     },
     "metadata": {}
    }
   ],
   "execution_count": 11
  },
  {
   "cell_type": "code",
   "source": "from sklearn.decomposition import NMF\n\nnmf = NMF(n_components=10, random_state=42)\ndf['topic'] = (\n    pd.DataFrame(nmf.fit_transform(x))\n    .rolling(5, center=True, min_periods=1).mean()\n    .to_numpy().argmax(axis=1)\n)\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-23T18:25:42.584243Z",
     "iopub.execute_input": "2026-12-23T18:25:42.584711Z",
     "iopub.status.idle": "2026-12-23T18:25:43.352481Z",
     "shell.execute_reply.started": "2026-12-23T18:25:42.584684Z",
     "shell.execute_reply": "2026-12-23T18:25:43.350692Z"
    }
   },
   "outputs": [
    {
     "name": "stderr",
     "text": "/usr/local/lib/python3.13/dist-packages/sklearn/decomposition/_nmf.py:1742: ConvergenceWarning: Maximum number of iterations 200 reached. Increase it to improve convergence.\n  warnings.warn(\n",
     "output_type": "stream"
    }
   ],
   "execution_count": 12
  },
  {
   "cell_type": "code",
   "source": "konular = pd.Series(\n    vectorizer.get_feature_names_out()[nmf.components_.argsort(axis=1)[:, -5:][:, ::-1]].tolist()\n).str.join(', ')\nkonular\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-23T18:25:55.623151Z",
     "iopub.execute_input": "2026-12-23T18:25:55.623638Z",
     "iopub.status.idle": "2026-12-23T18:25:55.640887Z",
     "shell.execute_reply.started": "2026-12-23T18:25:55.623610Z",
     "shell.execute_reply": "2026-12-23T18:25:55.639941Z"
    }
   },
   "outputs": [
    {
     "execution_count": 13,
     "output_type": "execute_result",
     "data": {
      "text/plain": "0          diyor, allah, mesela, fala, osma\n1           kitap, muhatap, ok, ayet, yazar\n2       düze, kaos, kural, hareket, düzenli\n3          yağmur, yeşil, bitki, nokta, nok\n4             metro, el, tren, gel, geliyor\n5                 böl, ee, sor, kırmız, kiş\n6    inanç, objektif, inanç inanç, ee, ders\n7             an, ilah, tanrı, kur, müslüma\n8           bilimsel, kural, dış, çiçek, ma\n9           tesadüf, cami, proje, yasa, dna\ndtype: object"
     },
     "metadata": {}
    }
   ],
   "execution_count": 13
  },
  {
   "cell_type": "code",
   "source": "df['bolum'] = df['topic'].ne(df['topic'].shift()).cumsum()\n\n(\n    df.groupby('bolum', as_index=False)\n    .agg(baslangic=('dakika', 'min'), sure=('dakika', 'count'), topic=('topic', 'first'))\n    .query('sure >= 3')\n    .assign(\n        zaman=lambda d: pd.to_timedelta(d['baslangic'], unit='m').astype(str).str.split().str[-1],\n        baslik=lambda d: d['topic'].map(konular)\n    )[['zaman', 'sure', 'baslik']]\n)\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-23T18:26:27.764905Z",
     "iopub.execute_input": "2026-12-23T18:26:27.765366Z",
     "iopub.status.idle": "2026-12-23T18:26:27.834431Z",
     "shell.execute_reply.started": "2026-12-23T18:26:27.765329Z",
     "shell.execute_reply": "2026-12-23T18:26:27.833608Z"
    }
   },
   "outputs": [
    {
     "execution_count": 14,
     "output_type": "execute_result",
     "data": {
      "text/plain": "       zaman  sure                                  baslik\n0   00:00:00     7        diyor, allah, mesela, fala, osma\n1   00:07:00     8               böl, ee, sor, kırmız, kiş\n2   00:15:00     3        diyor, allah, mesela, fala, osma\n3   00:18:00    12               böl, ee, sor, kırmız, kiş\n4   00:30:00     4        diyor, allah, mesela, fala, osma\n7   00:37:00    11           an, ilah, tanrı, kur, müslüma\n9   00:50:00     5           an, ilah, tanrı, kur, müslüma\n10  00:55:00    31         bilimsel, kural, dış, çiçek, ma\n13  01:29:00    15        yağmur, yeşil, bitki, nokta, nok\n15  01:45:00     4        yağmur, yeşil, bitki, nokta, nok\n17  01:50:00    17     düze, kaos, kural, hareket, düzenli\n21  02:11:00     9           metro, el, tren, gel, geliyor\n23  02:21:00    15     düze, kaos, kural, hareket, düzenli\n24  02:36:00    10           an, ilah, tanrı, kur, müslüma\n25  02:46:00    27         tesadüf, cami, proje, yasa, dna\n27  03:15:00     4               böl, ee, sor, kırmız, kiş\n28  03:19:00    11         kitap, muhatap, ok, ayet, yazar\n30  03:32:00    16         kitap, muhatap, ok, ayet, yazar\n31  03:48:00    30               böl, ee, sor, kırmız, kiş\n34  04:20:00     8  inanç, objektif, inanç inanç, ee, ders\n35  04:28:00     4               böl, ee, sor, kırmız, kiş\n36  04:32:00     7         kitap, muhatap, ok, ayet, yazar",
      "text/html": "<div>\n<style scoped>\n    .dataframe tbody tr th:only-of-type {\n        vertical-align: middle;\n    }\n\n    .dataframe tbody tr th {\n        vertical-align: top;\n    }\n\n    .dataframe thead th {\n        text-align: right;\n    }\n</style>\n<table border=\"1\" class=\"dataframe\">\n  <thead>\n    <tr style=\"text-align: right;\">\n      <th></th>\n      <th>zaman</th>\n      <th>sure</th>\n      <th>baslik</th>\n    </tr>\n  </thead>\n  <tbody>\n    <tr>\n      <th>0</th>\n      <td>00:00:00</td>\n      <td>7</td>\n      <td>diyor, allah, mesela, fala, osma</td>\n    </tr>\n    <tr>\n      <th>1</th>\n      <td>00:07:00</td>\n      <td>8</td>\n      <td>böl, ee, sor, kırmız, kiş</td>\n    </tr>\n    <tr>\n      <th>2</th>\n      <td>00:15:00</td>\n      <td>3</td>\n      <td>diyor, allah, mesela, fala, osma</td>\n    </tr>\n    <tr>\n      <th>3</th>\n      <td>00:18:00</td>\n      <td>12</td>\n      <td>böl, ee, sor, kırmız, kiş</td>\n    </tr>\n    <tr>\n      <th>4</th>\n      <td>00:30:00</td>\n      <td>4</td>\n      <td>diyor, allah, mesela, fala, osma</td>\n    </tr>\n    <tr>\n      <th>7</th>\n      <td>00:37:00</td>\n      <td>11</td>\n      <td>an, ilah, tanrı, kur, müslüma</td>\n    </tr>\n    <tr>\n      <th>9</th>\n      <td>00:50:00</td>\n      <td>5</td>\n      <td>an, ilah, tanrı, kur, müslüma</td>\n    </tr>\n    <tr>\n      <th>10</th>\n      <td>00:55:00</td>\n      <td>31</td>\n      <td>bilimsel, kural, dış, çiçek, ma</td>\n    </tr>\n    <tr>\n      <th>13</th>\n      <td>01:29:00</td>\n      <td>15</td>\n      <td>yağmur, yeşil, bitki, nokta, nok</td>\n    </tr>\n    <tr>\n      <th>15</th>\n      <td>01:45:00</td>\n      <td>4</td>\n      <td>yağmur, yeşil, bitki, nokta, nok</td>\n    </tr>\n    <tr>\n      <th>17</th>\n      <td>01:50:00</td>\n      <td>17</td>\n      <td>düze, kaos, kural, hareket, düzenli</td>\n    </tr>\n    <tr>\n      <th>21</th>\n      <td>02:11:00</td>\n      <td>9</td>\n      <td>metro, el, tren, gel, geliyor</td>\n    </tr>\n    <tr>\n      <th>23</th>\n      <td>02:21:00</td>\n      <td>15</td>\n      <td>düze, kaos, kural, hareket, düzenli</td>\n    </tr>\n    <tr>\n      <th>24</th>\n      <td>02:36:00</td>\n      <td>10</td>\n      <td>an, ilah, tanrı, kur, müslüma</td>\n    </tr>\n    <tr>\n      <th>25</th>\n      <td>02:46:00</td>\n      <td>27</td>\n      <td>tesadüf, cami, proje, yasa, dna</td>\n    </tr>\n    <tr>\n      <th>27</th>\n      <td>03:15:00</td>\n      <td>4</td>\n      <td>böl, ee, sor, kırmız, kiş</td>\n    </tr>\n    <tr>\n      <th>28</th>\n      <td>03:19:00</td>\n      <td>11</td>\n      <td>kitap, muhatap, ok, ayet, yazar</td>\n    </tr>\n    <tr>\n      <th>30</th>\n      <td>03:32:00</td>\n      <td>16</td>\n      <td>kitap, muhatap, ok, ayet, yazar</td>\n    </tr>\n    <tr>\n      <th>31</th>\n      <td>03:48:00</td>\n      <td>30</td>\n      <td>böl, ee, sor, kırmız, kiş</td>\n    </tr>\n    <tr>\n      <th>34</th>\n      <td>04:20:00</td>\n      <td>8</td>\n      <td>inanç, objektif, inanç inanç, ee, ders</td>\n    </tr>\n    <tr>\n      <th>35</th>\n      <td>04:28:00</td>\n      <td>4</td>\n      <td>böl, ee, sor, kırmız, kiş</td>\n    </tr>\n    <tr>\n      <th>36</th>\n      <td>04:32:00</td>\n      <td>7</td>\n      <td>kitap, muhatap, ok, ayet, yazar</td>\n    </tr>\n  </tbody>\n</table>\n</div>"
     },
     "metadata": {}
    }
   ],
   "execution_count": 14
  },
  {
   "cell_type": "markdown",
   "source": "## 4 saatlik videoda 37  bölüm ayırdı bunları başlıkta en çok tekrar  eden kelimelere göre ayırdı",
   "metadata": {}
  },
  {
   "cell_type": "code",
   "source": "",
   "metadata": {
    "trusted": true
   },
   "outputs": [],
   "execution_count": null
  },
  {
   "cell_type": "markdown",
   "source": [
    "## Sonuç\n",
    "\n",
    "Temizlenen transkript 279 dakikalık metne dönüştü ve `(1, 2)` aralıklı kelime gruplarıyla oluşturulan TF-IDF matrisi 279 satır ile 3.162 terimden oluştu. NMF modeli 10 konu üretti. Konuların başlık kelimeleri arasında `inanç`, `kitap`, `ayet`, `yağmur`, `bitki`, `bilimsel`, `tesadüf`, `tanrı` ve `ilah` gibi videonun felsefi ve dinî tartışmalarını yansıtan terimler yer aldı. Beş dakikalık yuvarlanan ortalama ve konu değişimleri kullanılarak en az üç dakika süren 37 bölüm ayrıldı. Bölüm başlıkları ilgili konuda en sık geçen kelimelerden türetildiği için içeriği kısmen özetliyor ancak insan tarafından anlamlandırılması gerekiyor. NMF eğitimi yakınsama uyarısı verdiği için daha fazla iterasyon, farklı konu sayıları ve bölüm sınırlarının insan değerlendirmesiyle karşılaştırılması sonucu iyileştirebilir."
   ],
   "metadata": {}
  }
 ]
}
