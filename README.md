# TikTok Scraper API

Scrape TikTok with a JSON API. This repo has working Python examples for DataGuru's TikTok scraper APIs: TikTok Post, TikTok Profile, TikTok Search and TikTok Shop.

[DataGuru](https://dataguru.cc) runs the scraping, proxies, retries and parsing, and returns clean JSON. You pay only for successful requests, from $0.0008 per request, out of a prepaid balance: no subscription. New accounts get $1.00 of free credit.

## TikTok APIs

| API | What it returns | Price | Page |
| --- | --- | --- | --- |
| [TikTok Post](#tiktok-post) | Get details of a public TikTok post/video: caption, creator, video download links, music, views, likes, shares and bookmarks. | $0.0008 | [https://dataguru.cc/apis/tiktok-post/](https://dataguru.cc/apis/tiktok-post/) |
| [TikTok Profile](#tiktok-profile) | Get a public TikTok profile: username, name, bio, follower and following counts, likes, verification, stats and profile photo. | $0.0008 | [https://dataguru.cc/apis/tiktok-profile/](https://dataguru.cc/apis/tiktok-profile/) |
| [TikTok Search](#tiktok-search) | Search TikTok for videos by keyword or hashtag with metrics, music details, and media URLs. | $0.0059 | [https://dataguru.cc/apis/tiktok-search/](https://dataguru.cc/apis/tiktok-search/) |
| [TikTok Shop](#tiktok-shop) | Scrape TikTok Shop product details, sale price, sales count, creator commission rate and seller profile. | $0.0035 | [https://dataguru.cc/apis/tiktok-shop/](https://dataguru.cc/apis/tiktok-shop/) |

## Quick start

1. Create a free account and an API key at [dashboard.dataguru.cc](https://dashboard.dataguru.cc).
2. Install and run:

```bash
git clone https://github.com/dataguru-cc/tiktok-scraper-api.git
cd tiktok-scraper-api
pip install -r requirements.txt
export DATAGURU_API_KEY="your key"
python examples/sdk_example.py tiktok-post
```

## Examples

Every example covers all 4 TikTok APIs. Pass an API name to run just one; with no name each script runs them all, and each call is billed at the price above.

| File | Style | Run |
| --- | --- | --- |
| [`examples/sdk_example.py`](examples/sdk_example.py) | [DataGuru Python SDK](https://github.com/dataguru-cc/dataguru-python) (`pip install dataguru-sdk`), one function per API, saves JSON to `output/` | `python examples/sdk_example.py` |
| [`examples/requests_example.py`](examples/requests_example.py) | Plain `requests`, synchronous | `python examples/requests_example.py` |
| [`examples/async_example.py`](examples/async_example.py) | `asyncio` + `httpx`, concurrent with a limit | `python examples/async_example.py` |
| [`examples/scrapy_spider.py`](examples/scrapy_spider.py) | Scrapy spider, items to JSON/CSV | `scrapy runspider examples/scrapy_spider.py -O tiktok.json` |

All requests use the header `Authorization: Api-Key YOUR_API_KEY`. Errors return `{"success": false, "error": {"code", "message", "request_id"}}`, with HTTP 402 when the balance runs out and 429 (with `Retry-After`) when rate limited. Failed requests are not charged.

## API reference

### TikTok Post

Get details of a public TikTok post/video: caption, creator, video download links, music, views, likes, shares and bookmarks.

- Endpoint: `POST https://api.dataguru.cc/api/v1/tiktok/post`
- Price: $0.0008 per successful request ($0.80 per 1,000)
- Rate limit: 100 requests/minute
- Page and live playground: https://dataguru.cc/apis/tiktok-post/
- Documentation: https://dataguru.cc/documentation/tiktok-post/

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `post_url` | string | yes | Public TikTok post or video URL, e.g. https://www.tiktok.com/@tiktok/video/7299103344556677 |

**Response fields:** `id`, `canonical_url`, `description`, `created_at`, `created_at_unix`, `schedule_time`, `location_created`, `index_enabled`, `text_language`, `is_advertisement`, `is_ai_generated_content`, `ai_generated_content_description`, `secret`, `private_item`, `for_friend`, `original_item`, `official_item`, `take_down`, `digged`, `collected`, `duet_enabled`, `stitch_enabled`, `item_comment_status`, `backend_type`, `content_desc`, `is_content_classified`, `content_classification_reason`, `stats`, `author`, `videos_and_audio`, `video`, `music`, `repost`, `hashtags`, `mentions`, `stickers_on_item`, `effect_stickers`, `anchors`, `warn_info`, `app_context`, plus `_metadata`

```bash
curl -X POST "https://api.dataguru.cc/api/v1/tiktok/post" \
  -H "Authorization: Api-Key $DATAGURU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"post_url": "https://www.tiktok.com/@khaby.lame/video/7681719358225239326"}'
```

<details><summary>Response schema</summary>

Values are type placeholders from the API's published schema, not real data.

```json
{
  "id": "7681719358225239326",
  "canonical_url": "https://www.tiktok.com/@khaby.lame/video/7681719358225239326",
  "description": "Well… that didn’t go as planned #learnfromkhaby #comedy ",
  "created_at": "2026-09-04T16:34:44.000Z",
  "created_at_unix": 1788539684,
  "schedule_time": null,
  "location_created": "US",
  "index_enabled": true,
  "text_language": "en",
  "is_advertisement": false,
  "is_ai_generated_content": false,
  "ai_generated_content_description": null,
  "secret": false,
  "private_item": false,
  "for_friend": false,
  "original_item": false,
  "official_item": false,
  "take_down": 0,
  "digged": false,
  "collected": false,
  "duet_enabled": true,
  "stitch_enabled": true,
  "item_comment_status": 0,
  "backend_type": null,
  "content_desc": "",
  "is_content_classified": false,
  "content_classification_reason": null,
  "stats": {
    "likes": 2400000,
    "comments": 33800,
    "shares": 43000,
    "plays": 21300000,
    "bookmarks": 110046,
    "reposts": 0
  },
  "author": {
    "id": "127905465618821121",
    "username": "khaby.lame",
    "nickname": "Khabane lame",
    "signature": "Alhamdulillah 🙏🏿\n\n If u wanna laugh u r in the right place😎",
    "avatar": "https://p16-common-sign.tiktokcdn-us.com/tos-useast8-avt-0068-tx2/08987e23b94057953fd4f1738694bf5f~tplv-tiktokx-cropcenter:100:100.jpeg?dr=9640&refresh_token=85e2b38f&x-expires=1797512400&x-signature=Zmn1zwhUyd1Q1JbzayKSKBZapSY%3D&t=4d5b0474&ps=13740610&shp=a5d48078&shcp=f20df69d&idc=useast5",
    "verified": true,
    "secret": false,
    "private_account": false,
    "open_favorite": false,
    "comment_setting": 0,
    "duet_setting": 0,
    "stitch_setting": 0,
    "room_id": null,
    "unique_id_modify_time": 0,
    "nickname_modify_time": 0,
    "created_at": "2016-08-10T22:02:34.000Z",
    "created_at_unix": 1470866554,
    "stats": {
      "followers": 163000000,
      "following": 82,
      "likes": -1594967296,
      "videos": 1363,
      "digg_count": 6752,
      "friends": 0
    }
  },
  "videos_and_audio": {
    "video_id": "7681719358225239326",
    "video_url": "https://www.tiktok.com/@khaby.lame/video/7681719358225239326",
    "music_id": "7681719448159619870",
    "music_title": "original sound",
    "music_author": "Khabane lame",
    "music_url": "https://v16m.tiktokcdn-us.com/526b5b803821ee6316465e47008d7d9d/6b2190f8/video/tos/useast8/tos-useast8-v-27dcd7-tx2/oQEaap8Aiv8irZBEA3vGRClCzAoRAJuzaytAV/?a=1233&bti=ODszNWYuMDE6&&bt=125&ft=GSDrKInz7ThG-5CVXq8Zmo&mime_type=audio_mpeg&rc=Mzt4dnE5cjxpZDMzaTU8NEBpMzt4dnE5cjxpZDMzaTU8NEAwb3E1MmRrM2FhLS1kMTJzYSMwb3E1MmRrM2FhLS1kMTJzcw%3D%3D&vvpl=1&l=202612151311041D45AD540D34480AEF07&btag=e00048000",
    "duration": 48,
    "cover_image_url": "https://p19-common-sign.tiktokcdn-us.com/tos-useast8-p-0068-tx2/ocklIYFbAlVjfsD1EADAQMmzRZqA5CEEAvEcfg~tplv-tiktokx-origin.image?dr=9636&x-expires=1797512400&x-signature=FnESH5H0LKXVEiy0PDXD%2BkQrcWs%3D&t=4d5b0474&ps=13740610&shp=81f88b70&shcp=43f4a2f9&idc=useast5",
    "dynamic_cover_url": "https://p16-common-sign.tiktokcdn-us.com/tos-useast8-p-0068-tx2/ocklIYFbAlVjfsD1EADAQMmzRZqA5CEEAvEcfg~tplv-tiktokx-origin.image?dr=9636&x-expires=1797512400&x-signature=AvEkjzDT6zb%2F0D6I9QaA9SxtUps%3D&t=4d5b0474&ps=13740610&shp=81f88b70&shcp=43f4a2f9&idc=useast5",
    "download_url": "https://v16-webapp-prime.us.tiktok.com/video/tos/useast8/tos-useast8-ve-0068c003-tx2/o4qkVDaF1BfIvAFRtE3EBzYQGmEJAOfGDK8DEP/?a=1988&bti=ODszNWYuMDE6&&bt=1104&ft=aEeq8qT0mIoPD12ImErS3wUbvLAbMeF~O5&mime_type=video_mp4&rc=PGk4OjQ3ZGc2MzdmNTY6OEBpanltO3A5cmdpZDMzaTczNEA0YDZfY2MyNi4xLTUxMDQyYSM0azFlMmRjMmFhLS1kMTJzcw%3D%3D&expire=1797513112&l=202612151311041D45AD540D34480AEF07&ply_type=2&policy=2&signature=c3c04d34aafb693b74c847f2b0cecaaf&tk=tt_chain_token&btag=e00088000",
    "play_url": "https://v16-webapp-prime.us.tiktok.com/video/tos/useast8/tos-useast8-ve-0068c001-tx2/ooEBHqvBF3KEEjFRmfEQQ1AVJ8AfP1taPqmIzD/?a=1988&bti=ODszNWYuMDE6&&bt=1219&ft=aEeq8qT0mIoPD12ImErS3wUbvLAbMeF~O5&mime_type=video_mp4&rc=ZGZmPDhpZ2U3aTgzMzhoNkBpanltO3A5cmdpZDMzaTczNEAtNS1iNF41X2AxL2MxXi1gYSM0azFlMmRjMmFhLS1kMTJzcw%3D%3D&expire=1797513112&l=202612151311041D45AD540D34480AEF07&ply_type=2&policy=2&signature=fdcf39ea2e0911527e47e83413e24be3&tk=tt_chain_token&btag=e00088000"
  },
  "video": {
    "id": "7681719358225239326",
    "height": 1280,
    "width": 720,
    "duration": 48,
    "ratio": "720p",
    "cover": "https://p19-common-sign.tiktokcdn-us.com/tos-useast8-p-0068-tx2/ocklIYFbAlVjfsD1EADAQMmzRZqA5CEEAvEcfg~tplv-tiktokx-origin.image?dr=9636&x-expires=1797512400&x-signature=FnESH5H0LKXVEiy0PDXD%2BkQrcWs%3D&t=4d5b0474&ps=13740610&shp=81f88b70&shcp=43f4a2f9&idc=useast5",
    "origin_cover": "https://p16-common-sign.tiktokcdn-us.com/tos-useast8-p-0068-tx2/oUSk82IQQQAqrYaeC5LU1gkvekVTfRAKGFeGDa~tplv-tiktokx-origin.image?dr=9636&x-expires=1797512400&x-signature=0SIr16tD92yWWEzvT0aLEt6%2FAmo%3D&t=4d5b0474&ps=13740610&shp=81f88b70&shcp=43f4a2f9&idc=useast5",
    "dynamic_cover": "https://p16-common-sign.tiktokcdn-us.com/tos-useast8-p-0068-tx2/ocklIYFbAlVjfsD1EADAQMmzRZqA5CEEAvEcfg~tplv-tiktokx-origin.image?dr=9636&x-expires=1797512400&x-signature=AvEkjzDT6zb%2F0D6I9QaA9SxtUps%3D&t=4d5b0474&ps=13740610&shp=81f88b70&shcp=43f4a2f9&idc=useast5",
    "play_url": "https://v16-webapp-prime.us.tiktok.com/video/tos/useast8/tos-useast8-ve-0068c001-tx2/ooEBHqvBF3KEEjFRmfEQQ1AVJ8AfP1taPqmIzD/?a=1988&bti=ODszNWYuMDE6&&bt=1219&ft=aEeq8qT0mIoPD12ImErS3wUbvLAbMeF~O5&mime_type=video_mp4&rc=ZGZmPDhpZ2U3aTgzMzhoNkBpanltO3A5cmdpZDMzaTczNEAtNS1iNF41X2AxL2MxXi1gYSM0azFlMmRjMmFhLS1kMTJzcw%3D%3D&expire=1797513112&l=202612151311041D45AD540D34480AEF07&ply_type=2&policy=2&signature=fdcf39ea2e0911527e47e83413e24be3&tk=tt_chain_token&btag=e00088000",
    "download_url": "https://v16-webapp-prime.us.tiktok.com/video/tos/useast8/tos-useast8-ve-0068c003-tx2/o4qkVDaF1BfIvAFRtE3EBzYQGmEJAOfGDK8DEP/?a=1988&bti=ODszNWYuMDE6&&bt=1104&ft=aEeq8qT0mIoPD12ImErS3wUbvLAbMeF~O5&mime_type=video_mp4&rc=PGk4OjQ3ZGc2MzdmNTY6OEBpanltO3A5cmdpZDMzaTczNEA0YDZfY2MyNi4xLTUxMDQyYSM0azFlMmRjMmFhLS1kMTJzcw%3D%3D&expire=1797513112&l=202612151311041D45AD540D34480AEF07&ply_type=2&policy=2&signature=c3c04d34aafb693b74c847f2b0cecaaf&tk=tt_chain_token&btag=e00088000",
    "format": "mp4",
    "bitrate": 1248566,
    "codec_type": "h264",
    "definition": "720p",
    "volume_info": {
      "loudness": -23.5,
      "peak": 0.42658
    }
  },
  "music": {
    "id": "7681719448159619870",
    "title": "original sound",
    "author": "Khabane lame",
    "album": "",
    "duration": 48,
    "cover": "https://p16-common-sign.tiktokcdn-us.com/tos-useast8-avt-0068-tx2/08987e23b94057953fd4f1738694bf5f~tplv-tiktokx-cropcenter:1080:1080.jpeg?dr=9640&refresh_token=b450251f&x-expires=1797512400&x-signature=XB0ryvZNsUfyvrsiz7%2FXSH%2FhmZI%3D&t=4d5b0474&ps=13740610&shp=a5d48078&shcp=81f88b70&idc=useast5",
    "play_url": "https://v16m.tiktokcdn-us.com/526b5b803821ee6316465e47008d7d9d/6b2190f8/video/tos/useast8/tos-useast8-v-27dcd7-tx2/oQEaap8Aiv8irZBEA3vGRClCzAoRAJuzaytAV/?a=1233&bti=ODszNWYuMDE6&&bt=125&ft=GSDrKInz7ThG-5CVXq8Zmo&mime_type=audio_mpeg&rc=Mzt4dnE5cjxpZDMzaTU8NEBpMzt4dnE5cjxpZDMzaTU8NEAwb3E1MmRrM2FhLS1kMTJzYSMwb3E1MmRrM2FhLS1kMTJzcw%3D%3D&vvpl=1&l=202612151311041D45AD540D34480AEF07&btag=e00048000",
    "original": true,
    "precise_duration": {
      "precise_duration": 48.69219,
      "precise_shoot_duration": 48.69219,
      "precise_audition_duration": 48.69219,
      "precise_video_duration": 48.69219
    }
  },
  "repost": {
    "can_repost": true
  },
  "hashtags": [
    {
      "id": "1697657584273413",
      "title": "learnfromkhaby",
      "url": "https://www.tiktok.com/tag/learnfromkhaby"
    },
    {
      "id": "1606334392378370",
      "title": "comedy",
      "url": "https://www.tiktok.com/tag/comedy"
    }
  ],
  "mentions": [],
  "stickers_on_item": [],
  "effect_stickers": [],
  "anchors": [],
  "warn_info": [],
  "app_context": {
    "language": "en",
    "region": "US",
    "request_id": "17973402640952902439",
    "cluster_region": "TTP"
  },
  "_metadata": {
    "request_id": "3f6c1a2e-8b4d-4c1e-9a7f-2d5e6b7c8d9e",
    "execution_time_ms": 842,
    "endpoint": "TikTok Post",
    "mode": "live",
    "format": "json",
    "timestamp": "2026-01-01T12:00:00+00:00"
  }
}
```

</details>

### TikTok Profile

Get a public TikTok profile: username, name, bio, follower and following counts, likes, verification, stats and profile photo.

- Endpoint: `POST https://api.dataguru.cc/api/v1/tiktok/profile`
- Price: $0.0008 per successful request ($0.80 per 1,000)
- Rate limit: 100 requests/minute
- Page and live playground: https://dataguru.cc/apis/tiktok-profile/
- Documentation: https://dataguru.cc/documentation/tiktok-profile/

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `profile_url` | string | yes | Public TikTok profile URL or username, e.g. https://www.tiktok.com/@tiktok |

**Response fields:** `id`, `short_id`, `username`, `nickname`, `profile_url`, `bio`, `security_user_id`, `avatar`, `verified`, `private_account`, `is_secret`, `is_commerce_account`, `commerce_category`, `is_seller`, `is_organization`, `is_ad_virtual`, `is_embed_banned`, `ftc`, `bio_link`, `region`, `language`, `created_at`, `created_at_iso`, `username_last_changed_at`, `nickname_last_changed_at`, `followers`, `following`, `likes`, `video_count`, `digg_count`, `friend_count`, `duet_setting`, `stitch_setting`, `comment_setting`, `download_setting`, `following_visibility`, `open_favorite`, `relation`, `profile_tabs`, `is_live`, plus `_metadata`

```bash
curl -X POST "https://api.dataguru.cc/api/v1/tiktok/profile" \
  -H "Authorization: Api-Key $DATAGURU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"profile_url": "https://www.tiktok.com/@tiktok"}'
```

<details><summary>Response schema</summary>

Values are type placeholders from the API's published schema, not real data.

```json
{
  "id": "107955",
  "short_id": null,
  "username": "tiktok",
  "nickname": "TikTok",
  "profile_url": "https://www.tiktok.com/@tiktok",
  "bio": "Your next discovery is waiting on TikTok.",
  "security_user_id": "MS4wLjABAAAAv7iSuuXDJGDvJkmH_vz1qkDZYo1apxgzaxdBSeIuPiM",
  "avatar": "https://p19-common-sign.tiktokcdn-us.com/tos-useast5-avt-0068-tx/ba67b11de451691939223e9d978e613a~tplv-tiktokx-cropcenter:1080:1080.jpeg?dr=9640&refresh_token=e50c5741&x-expires=1797512400&x-signature=BpkysnqVN5VB4dlc8ZO%2BrpZNW8k%3D&t=4d5b0474&ps=13740610&shp=a5d48078&shcp=81f88b70&idc=useast5",
  "verified": true,
  "private_account": false,
  "is_secret": false,
  "is_commerce_account": true,
  "commerce_category": "Others",
  "is_seller": false,
  "is_organization": true,
  "is_ad_virtual": false,
  "is_embed_banned": false,
  "ftc": false,
  "bio_link": null,
  "region": null,
  "language": "en",
  "created_at": 1425144149,
  "created_at_iso": "2015-02-28T17:22:29.000Z",
  "username_last_changed_at": null,
  "nickname_last_changed_at": 1638559600,
  "followers": 97916313,
  "following": 2,
  "likes": 472493514,
  "video_count": 1524,
  "digg_count": 0,
  "friend_count": 2,
  "duet_setting": 0,
  "stitch_setting": 0,
  "comment_setting": 0,
  "download_setting": 0,
  "following_visibility": 1,
  "open_favorite": false,
  "relation": 0,
  "profile_tabs": {
    "music": false,
    "questions": true,
    "playlists": true,
    "can_expand_playlist": true
  },
  "is_live": false,
  "room_id": null,
  "recommend_reason": null,
  "canonical_url": "https://www.tiktok.com/@tiktok",
  "share_title": "TikTok on TikTok",
  "share_description": "@tiktok 97.9m Followers, 2 Following, 472.5m Likes - Watch awesome short videos created by TikTok",
  "_metadata": {
    "request_id": "3f6c1a2e-8b4d-4c1e-9a7f-2d5e6b7c8d9e",
    "execution_time_ms": 842,
    "endpoint": "TikTok Profile",
    "mode": "live",
    "format": "json",
    "timestamp": "2026-01-01T12:00:00+00:00"
  }
}
```

</details>

### TikTok Search

Search TikTok for videos by keyword or hashtag with metrics, music details, and media URLs.

- Endpoint: `POST https://api.dataguru.cc/api/v1/tiktok/search`
- Price: $0.0059 per successful request ($5.90 per 1,000)
- Rate limit: 100 requests/minute
- Page and live playground: https://dataguru.cc/apis/tiktok-search/
- Documentation: https://dataguru.cc/documentation/tiktok-search/

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | integer | no | Number of video results to return. Default: `5`. |
| `query` | string | yes | Search keyword, hashtag or search URL (e.g. cooking or #cooking) |

**Response fields:** `query`, `search_url`, `total_results`, `results`, plus `_metadata`

```bash
curl -X POST "https://api.dataguru.cc/api/v1/tiktok/search" \
  -H "Authorization: Api-Key $DATAGURU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "cooking"}'
```

<details><summary>Response schema</summary>

Values are type placeholders from the API's published schema, not real data.

```json
{
  "tiktok_search": {
    "query": "cooking",
    "search_url": "https://www.tiktok.com/search?q=cooking",
    "total_results": 5,
    "results": [
      {
        "video_id": "7687169078343011606",
        "video_url": "https://www.tiktok.com/@cookingtales11/video/7687169078343011606",
        "description": "Try this mouthwatering Mutton pulao and thank me later 😌 Ingredients: 5 tbsp oil Mutton, cut into 1–1½ inch pieces 2 tbsp tomato purée 1 tbsp ginger-garlic paste 2 tomatoes 1 fried onion 5–6 cloves 2 bay leaves 2 cinnamon sticks ½ tbsp whole black pepper 2 black cardamoms 2½ glasses water 2 garlic bulbs 4–5 dried red chillies 1 tbsp black pepper powder 1 tbsp cumin powder 1 tbsp coriander powder…",
        "created_at": "2026-09-19T09:02:13.000Z",
        "music_id": "7216271283771329285",
        "music_title": "original sound",
        "music_author": "Towards Allah - إِلَى الله",
        "music_url": "https://v16m.tiktokcdn-us.com/aec01c34e1a0d5f2c49e374051e25525/6b21913b/video/tos/useast5/tos-useast5-v-27dcd7c799-tx/a1c1b295d4b1479f8114ce421de3531f/?a=1233&bti=ODszNWYuMDE6&&bt=125&ft=GSDrKInz7ThQp5CVXq8Zmo&mime_type=audio_mpeg&rc=anVseTk6ZjRvajMzNzU8M0BpanVseTk6ZjRvajMzNzU8M0AwbmFhcjRnZWZgLS1kMTZzYSMwbmFhcjRnZWZgLS1kMTZzcw%3D%3D&vvpl=1&l=202612151311323A10C966FFF9190D083A&btag=e00050000",
        "duration": 86,
        "cover_image_url": "https://p16-common-sign.tiktokcdn-us.com/tos-no1a-p-0037-no/o4AA6MiIEFgqJzrfkTikuHC2c5fXDEA8BCkRA6~tplv-tiktokx-origin.image?dr=9636&x-expires=1797512400&x-signature=D4NnyCKo5Nre6ft7kwcBoh6cf9A%3D&t=4d5b0474&ps=13740610&shp=81f88b70&shcp=43f4a2f9&idc=useast5",
        "dynamic_cover_url": "https://p16-common-sign.tiktokcdn-us.com/tos-no1a-p-0037-no/o4AA6MiIEFgqJzrfkTikuHC2c5fXDEA8BCkRA6~tplv-tiktokx-origin.image?dr=9636&x-expires=1797512400&x-signature=D4NnyCKo5Nre6ft7kwcBoh6cf9A%3D&t=4d5b0474&ps=13740610&shp=81f88b70&shcp=43f4a2f9&idc=useast5",
        "download_url": "https://v16-webapp-prime.us.tiktok.com/video/tos/no1a/tos-no1a-ve-0068-no/osHcqVdFQDeJAXUtTAIgTALnPTeXDoMOIR48je/?a=1988&bti=ODszNWYuMDE6&&bt=2030&ft=aEeq8qT0mIoPD12YaErS3wUdljAbMeF~O5&mime_type=video_mp4&rc=O2VpNzc0M2RkOmc6OGc0ZkBpM3k2ZHM5cmw3ZDMzbzczNUAtLTYuNjQ1XjQxMGNgLzEvYSNpaHFsMmRjbmthLS1kMTFzcw%3D%3D&expire=1797513154&l=202612151311323A10C966FFF9190D083A&ply_type=2&policy=2&signature=1cba94e373c6a06f1841c5f536c044bc&tk=tt_chain_token&btag=e00090000",
        "play_url": "https://v16-webapp-prime.us.tiktok.com/video/tos/no1a/tos-no1a-ve-0068-no/osHcqVdFQDeJAXUtTAIgTALnPTeXDoMOIR48je/?a=1988&bti=ODszNWYuMDE6&&bt=2030&ft=aEeq8qT0mIoPD12YaErS3wUdljAbMeF~O5&mime_type=video_mp4&rc=O2VpNzc0M2RkOmc6OGc0ZkBpM3k2ZHM5cmw3ZDMzbzczNUAtLTYuNjQ1XjQxMGNgLzEvYSNpaHFsMmRjbmthLS1kMTFzcw%3D%3D&expire=1797513154&l=202612151311323A10C966FFF9190D083A&ply_type=2&policy=2&signature=1cba94e373c6a06f1841c5f536c044bc&tk=tt_chain_token&btag=e00090000",
        "view_count": 13900000,
        "like_count": 721100,
        "comment_count": 3753,
        "share_count": 104900,
        "collect_save_count": 222697
      },
      {
        "video_id": "7711448337098083614",
        "video_url": "https://www.tiktok.com/@thezachchoi/video/7711448337098083614",
        "description": "Crispy Potato Nuggets 🥔✨ Prep Time: 15 mins | Cook Time: 20 mins | Servings: 3-4 INGREDIENTS Potato Nuggets 4 medium Yukon Gold potatoes, peeled and cut into even chunks 2 slices bread 3 tbsp cornstarch 1 1/2 tsp salt (split: 1 tsp for boiling water, 1/2 tsp for dough) 1 tsp pepper 1 tsp paprika 1 tsp garlic powder 1 tsp aromatic seasoning 1/2 tsp chili flakes Oil, for frying INSTRUCTIONS 1…",
        "created_at": "2026-11-23T19:18:23.000Z",
        "music_id": "7711448395809966878",
        "music_title": "original sound",
        "music_author": "Zach Choi",
        "music_url": "https://v16m.tiktokcdn-us.com/70c924856c7754eedf5fff64d2d17cad/6b219121/video/tos/useast8/tos-useast8-v-27dcd7-tx2/oowUSfJJdAHJDeAIAQ5ECABVIEBFIxhNrBGaAA/?a=1233&bti=ODszNWYuMDE6&&bt=125&ft=GSDrKInz7ThQp5CVXq8Zmo&mime_type=audio_mpeg&rc=ajMza3Y5cjM8ZjMzaTU8NEBpajMza3Y5cjM8ZjMzaTU8NEBocWlqMmQ0MC9hLS1kMTJzYSNocWlqMmQ0MC9hLS1kMTJzcw%3D%3D&vvpl=1&l=20261215131132CC62ACF51590B20CB5D5&btag=e00050000",
        "duration": 60,
        "cover_image_url": "https://p19-common-sign.tiktokcdn-us.com/tos-useast8-p-0068-tx2/ooE8pFCjqDWkCVI3kA7oAJY5QfkfbNIEhxQfRE~tplv-tiktokx-origin.image?dr=9636&x-expires=1797512400&x-signature=DFGAzxU4xKSvdOkbkXmNP3GbvRM%3D&t=4d5b0474&ps=13740610&shp=81f88b70&shcp=43f4a2f9&idc=useast5",
        "dynamic_cover_url": "https://p16-common-sign.tiktokcdn-us.com/tos-useast8-p-0068-tx2/o4E5kWFIjIbAYqRfpIIBoVDWImeFEIfRCAg3kC~tplv-tiktokx-origin.image?dr=9636&x-expires=1797512400&x-signature=A7pmXSfhcq5TomhztGXAcosY5qs%3D&t=4d5b0474&ps=13740610&shp=81f88b70&shcp=43f4a2f9&idc=useast5",
        "download_url": "https://v16-webapp-prime.us.tiktok.com/video/tos/useast8/tos-useast8-pve-0068-tx2/oobWsy3VMAkpQjYRAIFeCkqDffok5aREIIC8EE/?a=1988&bti=ODszNWYuMDE6&&bt=1692&ft=aEeq8qT0mIoPD12YaErS3wUpNHAbMeF~O5&mime_type=video_mp4&rc=ZjM5NzVpNWk1ZzU4NWg5M0BpM2xld245cnk7ZjMzaTczNEAxMzYyYjFiNjYxXy4zMmAxYSNjbS5qMmRzcS9hLS1kMTJzcw%3D%3D&expire=1797513153&l=20261215131132CC62ACF51590B20CB5D5&ply_type=2&policy=2&signature=09dfac32a186403672d73f9c806887f9&tk=tt_chain_token&btag=e00090000",
        "play_url": "https://v16-webapp-prime.us.tiktok.com/video/tos/useast8/tos-useast8-pve-0068-tx2/oobWsy3VMAkpQjYRAIFeCkqDffok5aREIIC8EE/?a=1988&bti=ODszNWYuMDE6&&bt=1692&ft=aEeq8qT0mIoPD12YaErS3wUpNHAbMeF~O5&mime_type=video_mp4&rc=ZjM5NzVpNWk1ZzU4NWg5M0BpM2xld245cnk7ZjMzaTczNEAxMzYyYjFiNjYxXy4zMmAxYSNjbS5qMmRzcS9hLS1kMTJzcw%3D%3D&expire=1797513153&l=20261215131132CC62ACF51590B20CB5D5&ply_type=2&policy=2&signature=09dfac32a186403672d73f9c806887f9&tk=tt_chain_token&btag=e00090000",
        "view_count": 19800000,
        "like_count": 1700000,
        "comment_count": 4652,
        "share_count": 182700,
        "collect_save_count": 513942
      }
    ]
  },
  "_metadata": {
    "request_id": "3f6c1a2e-8b4d-4c1e-9a7f-2d5e6b7c8d9e",
    "execution_time_ms": 842,
    "endpoint": "TikTok Search",
    "mode": "live",
    "format": "json",
    "timestamp": "2026-01-01T12:00:00+00:00"
  }
}
```

</details>

### TikTok Shop

Scrape TikTok Shop product details, sale price, sales count, creator commission rate and seller profile.

- Endpoint: `POST https://api.dataguru.cc/api/v1/tiktok/shop`
- Price: $0.0035 per successful request ($3.50 per 1,000)
- Rate limit: 100 requests/minute
- Page and live playground: https://dataguru.cc/apis/tiktok-shop/
- Documentation: https://dataguru.cc/documentation/tiktok-shop/

This API needs a real input value: replace the placeholder in the examples, then run it by name.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `product_url` | string | yes | TikTok Shop product URL or ID (e.g. https://shop.tiktok.com/view/product/1732456455872549375) |

**Response fields:** `tiktok_shop`, `error`, `product_id`, `product_url`, plus `_metadata`

```bash
curl -X POST "https://api.dataguru.cc/api/v1/tiktok/shop" \
  -H "Authorization: Api-Key $DATAGURU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_url": "https://shop.tiktok.com/view/product/<product-id>"}'
```

<details><summary>Response schema</summary>

Values are type placeholders from the API's published schema, not real data.

```json
{
  "tiktok_shop": {
    "product_id": "1732456455872549375",
    "product_url": "https://shop.tiktok.com/view/product/1732456455872549375",
    "product_title": "Womens Nike V5 RNR",
    "brand": "NIKE",
    "flash_sale_price": 105.95,
    "original_price": null,
    "currency": "USD",
    "currency_symbol": "$",
    "price_display": "$105.95",
    "total_sold_units": 1099,
    "sold_count_note": {
      "title": "Items sold",
      "text": "The number of items sold globally since this item was listed on TikTok Shop excluding items that have been returned."
    },
    "commission_rate_for_creators_pct": null,
    "default_sku_id": "1732456456230769151",
    "status": 1,
    "images": [
      "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/7d79f0438e5a4a70968da2fe53f841fb~tplv-fhlh96nyum-crop-webp:800:800.webp?dr=12190&t=555f072d&ps=933b5bde&shp=c940a200&shcp=9b759fb9&idc=useast5&from=3376456192",
      "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/7d6107ab563a464e9290afacadf7493f~tplv-fhlh96nyum-crop-webp:800:800.webp?dr=12190&t=555f072d&ps=933b5bde&shp=c940a200&shcp=9b759fb9&idc=useast5&from=3376456192",
      "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/9c2d6260e4184825b6ca94917e63bc73~tplv-fhlh96nyum-crop-webp:800:800.webp?dr=12190&t=555f072d&ps=933b5bde&shp=c940a200&shcp=9b759fb9&idc=useast5&from=3376456192",
      "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/c1de1f7778774a8db0977b4138c7c43c~tplv-fhlh96nyum-crop-webp:800:800.webp?dr=12190&t=555f072d&ps=933b5bde&shp=c940a200&shcp=9b759fb9&idc=useast5&from=3376456192",
      "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/1ca320f1924646fc95d3bd66f62ffe68~tplv-fhlh96nyum-crop-webp:800:800.webp?dr=12190&t=555f072d&ps=933b5bde&shp=c940a200&shcp=9b759fb9&idc=useast5&from=3376456192"
    ],
    "main_image": "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/7d79f0438e5a4a70968da2fe53f841fb~tplv-fhlh96nyum-crop-webp:800:800.webp?dr=12190&t=555f072d&ps=933b5bde&shp=c940a200&shcp=9b759fb9&idc=useast5&from=3376456192",
    "categories": null,
    "breadcrumb": null,
    "specifications": [
      {
        "name": "Brand",
        "value": "NIKE"
      },
      {
        "name": "Insole cushioning",
        "value": "Foam"
      }
    ],
    "sale_props": [
      {
        "prop_id": "7653414728655718158",
        "prop_name": "Size",
        "has_image": false,
        "values": [
          {
            "prop_value_id": "7652734647867180813",
            "prop_value": "6",
            "image": null
          },
          {
            "prop_value_id": "7641909356543428374",
            "prop_value": "6.5",
            "image": null
          }
        ]
      },
      {
        "prop_id": "7653167235739387661",
        "prop_name": "Color",
        "has_image": false,
        "values": [
          {
            "prop_value_id": "7654616450722170638",
            "prop_value": "White",
            "image": null
          }
        ]
      }
    ],
    "skus": [
      {
        "sku_id": "1732456456230769151",
        "status": 1,
        "stock": 54,
        "purchase_limit": 200,
        "warehouse_id": "7601117482002335519",
        "price": 105.95,
        "currency": "USD",
        "sale_props": [
          {
            "prop_id": "7653414728655718158",
            "prop_name": "Size",
            "prop_value_id": "7652734647867180813",
            "prop_value": "6"
          },
          {
            "prop_id": "7653167235739387661",
            "prop_name": "Color",
            "prop_value_id": "7654616450722170638",
            "prop_value": "White"
          }
        ]
      },
      {
        "sku_id": "1732456456230834687",
        "status": 2,
        "stock": 0,
        "purchase_limit": 200,
        "warehouse_id": "7601117482002335519",
        "price": 105.95,
        "currency": "USD",
        "sale_props": [
          {
            "prop_id": "7653414728655718158",
            "prop_name": "Size",
            "prop_value_id": "7641909356543428374",
            "prop_value": "6.5"
          },
          {
            "prop_id": "7653167235739387661",
            "prop_name": "Color",
            "prop_value_id": "7654616450722170638",
            "prop_value": "White"
          }
        ]
      }
    ],
    "description": {
      "bullets": [
        "Mesh upper",
        "Synthetic overlays",
        "Traditional lacing system",
        "Padded ankle collar",
        "Foam midsole"
      ],
      "text": "Buy Womens Nike V5 RNR on TikTok Shop. Discover great prices on  and get free shipping on eligible items. Shop now for exclusive deals!"
    },
    "shipping": {
      "free_shipping": false,
      "reachable": true,
      "delivery_name": "Standard shipping",
      "delivery_min_days": 1,
      "delivery_max_days": 4,
      "lead_time": "Dec 16 - Dec 19",
      "shipping_fee": 10.95,
      "shipping_fee_currency": "USD",
      "original_shipping_fee": 10.95,
      "logistics_service_id": "7129736060325594926",
      "descriptions": [
        "Estimated delivery Dec 16 – 19",
        "Usually ships next day",
        "$10.95 shipping on this order"
      ]
    },
    "promotions": null,
    "reviews": {
      "product_rating": 4.4,
      "review_count": 82,
      "has_more": null,
      "rating_breakdown": null,
      "samples": null
    },
    "shop_seller_profile": {
      "seller_name": "DTLR",
      "seller_id": "7494385972082738687",
      "global_seller_id": "7494385972082738687",
      "creator_name": "DTLR",
      "shop_link": "https://shop.tiktok.com/us/store/dtlr/7494385972082738687",
      "shop_logo": "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/f196073ea0f646fe8de8238e1f59d00f~tplv-fhlh96nyum-resize-webp:300:300.webp?dr=12185&t=555f072d&ps=933b5bde&shp=905da467&shcp=e1be8f53&idc=useast5&from=2422056039",
      "shop_rating": 4.7,
      "best_rating": 5.0,
      "worst_rating": 0.0,
      "followers_count": 113677,
      "format_followers_count": "113.6K+",
      "sold_count": 129733,
      "format_sold_count": "129.7K",
      "review_count": 15482,
      "product_count": 4601,
      "video_count": 6721,
      "region": "US",
      "identity_label": "OFFICIAL SHOP",
      "description": "Shop DTLR on TikTok Shop! 129.7K sold, 113.6K+ followers. 92+% positive feedback. 0+% Ships in 48h, 67+% replies in 24h. Join the trend!"
    }
  },
  "_metadata": {
    "request_id": "3f6c1a2e-8b4d-4c1e-9a7f-2d5e6b7c8d9e",
    "execution_time_ms": 842,
    "endpoint": "TikTok Shop",
    "mode": "live",
    "format": "json",
    "timestamp": "2026-01-01T12:00:00+00:00"
  }
}
```

</details>

## More

- Python SDK and examples for all DataGuru APIs: [github.com/dataguru-cc/dataguru-python](https://github.com/dataguru-cc/dataguru-python) ([docs](https://dataguru-python.readthedocs.io/))
- Every API, with a live playground: [https://dataguru.cc/apis/](https://dataguru.cc/apis/)
- Use DataGuru from Claude, ChatGPT or Cursor through the MCP server: [https://dataguru.cc/mcp/](https://dataguru.cc/mcp/)
- Run thousands of inputs from a CSV at half price with batch jobs: [https://dataguru.cc/documentation/](https://dataguru.cc/documentation/)
- Other scraper APIs: [1688](https://github.com/dataguru-cc/1688-scraper-api), [Airbnb](https://github.com/dataguru-cc/airbnb-scraper-api), [Alibaba](https://github.com/dataguru-cc/alibaba-scraper-api), [AliExpress](https://github.com/dataguru-cc/aliexpress-scraper-api), [Amazon](https://github.com/dataguru-cc/amazon-scraper-api), [Apple App Store](https://github.com/dataguru-cc/apple-app-store-scraper-api), [arXiv](https://github.com/dataguru-cc/arxiv-scraper-api), [ASOS](https://github.com/dataguru-cc/asos-scraper-api), [Best Buy](https://github.com/dataguru-cc/best-buy-scraper-api), [Booking.com](https://github.com/dataguru-cc/booking-scraper-api), [Brave Search](https://github.com/dataguru-cc/brave-search-scraper-api), [CA State Bar](https://github.com/dataguru-cc/california-state-bar-scraper-api), [Capterra](https://github.com/dataguru-cc/capterra-scraper-api), [CoinGecko](https://github.com/dataguru-cc/coingecko-scraper-api), [CoinMarketCap](https://github.com/dataguru-cc/coinmarketcap-scraper-api), [Companies House](https://github.com/dataguru-cc/companies-house-scraper-api), [Costco](https://github.com/dataguru-cc/costco-scraper-api), [CourtListener](https://github.com/dataguru-cc/courtlistener-scraper-api), [Crunchbase](https://github.com/dataguru-cc/crunchbase-scraper-api), [Direct Macro](https://github.com/dataguru-cc/direct-macro-scraper-api), [Discord](https://github.com/dataguru-cc/discord-scraper-api), [DoorDash](https://github.com/dataguru-cc/doordash-scraper-api), [eBay](https://github.com/dataguru-cc/ebay-scraper-api), [Etsy](https://github.com/dataguru-cc/etsy-scraper-api), [Expedia](https://github.com/dataguru-cc/expedia-scraper-api), [Fiverr](https://github.com/dataguru-cc/fiverr-scraper-api), [FL Attorneys](https://github.com/dataguru-cc/florida-attorneys-scraper-api), [Flipkart](https://github.com/dataguru-cc/flipkart-scraper-api), [GitHub](https://github.com/dataguru-cc/github-scraper-api), [Glassdoor](https://github.com/dataguru-cc/glassdoor-scraper-api), [Google Flights](https://github.com/dataguru-cc/google-flights-scraper-api), [Google Patents](https://github.com/dataguru-cc/google-patents-scraper-api), [Google Play](https://github.com/dataguru-cc/google-play-scraper-api), [Google Scholar](https://github.com/dataguru-cc/google-scholar-scraper-api), [Google Search](https://github.com/dataguru-cc/google-search-scraper-api), [Grubhub](https://github.com/dataguru-cc/grubhub-scraper-api), [Home Depot](https://github.com/dataguru-cc/home-depot-scraper-api), [Hotels.com](https://github.com/dataguru-cc/hotels-com-scraper-api), [Instagram](https://github.com/dataguru-cc/instagram-scraper-api), [Investing.com](https://github.com/dataguru-cc/investing-com-scraper-api), [Justia](https://github.com/dataguru-cc/justia-scraper-api), [Kayak](https://github.com/dataguru-cc/kayak-scraper-api), [Kick](https://github.com/dataguru-cc/kick-scraper-api), [Lazada](https://github.com/dataguru-cc/lazada-scraper-api), [LinkedIn](https://github.com/dataguru-cc/linkedin-scraper-api), [MarketWatch](https://github.com/dataguru-cc/marketwatch-scraper-api), [Mercado Libre](https://github.com/dataguru-cc/mercado-libre-scraper-api), [Monster](https://github.com/dataguru-cc/monster-scraper-api), [NY Attorneys](https://github.com/dataguru-cc/new-york-attorneys-scraper-api), [OpenCorporates](https://github.com/dataguru-cc/opencorporates-scraper-api), [OpenTable](https://github.com/dataguru-cc/opentable-scraper-api), [PACER](https://github.com/dataguru-cc/pacer-scraper-api), [Pennsylvania Attorneys](https://github.com/dataguru-cc/pennsylvania-attorneys-scraper-api), [PitchBook](https://github.com/dataguru-cc/pitchbook-scraper-api), [Product Hunt](https://github.com/dataguru-cc/product-hunt-scraper-api), [PubMed](https://github.com/dataguru-cc/pubmed-scraper-api), [Reddit](https://github.com/dataguru-cc/reddit-scraper-api), [Redfin](https://github.com/dataguru-cc/redfin-scraper-api), [Resy](https://github.com/dataguru-cc/resy-scraper-api), [Rightmove](https://github.com/dataguru-cc/rightmove-scraper-api), [SEC EDGAR](https://github.com/dataguru-cc/sec-edgar-scraper-api), [Seeking Alpha](https://github.com/dataguru-cc/seeking-alpha-scraper-api), [SHEIN](https://github.com/dataguru-cc/shein-scraper-api), [Shopee](https://github.com/dataguru-cc/shopee-scraper-api), [Skyscanner](https://github.com/dataguru-cc/skyscanner-scraper-api), [Stack Overflow](https://github.com/dataguru-cc/stack-overflow-scraper-api), [State Bar of Texas](https://github.com/dataguru-cc/state-bar-of-texas-scraper-api), [Taobao](https://github.com/dataguru-cc/taobao-scraper-api), [Target](https://github.com/dataguru-cc/target-scraper-api), [TradingView](https://github.com/dataguru-cc/tradingview-scraper-api), [TripAdvisor](https://github.com/dataguru-cc/tripadvisor-scraper-api), [Trulia](https://github.com/dataguru-cc/trulia-scraper-api), [TrustRadius](https://github.com/dataguru-cc/trustradius-scraper-api), [Twitch](https://github.com/dataguru-cc/twitch-scraper-api), [Uber Eats](https://github.com/dataguru-cc/uber-eats-scraper-api), [Upwork](https://github.com/dataguru-cc/upwork-scraper-api), [USPTO](https://github.com/dataguru-cc/uspto-scraper-api), [Vrbo](https://github.com/dataguru-cc/vrbo-scraper-api), [Walmart](https://github.com/dataguru-cc/walmart-scraper-api), [Wayfair](https://github.com/dataguru-cc/wayfair-scraper-api), [WIPO](https://github.com/dataguru-cc/wipo-scraper-api), [X (Twitter)](https://github.com/dataguru-cc/twitter-scraper-api), [Yahoo Finance](https://github.com/dataguru-cc/yahoo-finance-scraper-api), [Yelp](https://github.com/dataguru-cc/yelp-scraper-api), [YouTube](https://github.com/dataguru-cc/youtube-scraper-api), [Zillow](https://github.com/dataguru-cc/zillow-scraper-api), [ZoomInfo](https://github.com/dataguru-cc/zoominfo-scraper-api), [Zoopla](https://github.com/dataguru-cc/zoopla-scraper-api)

## License

The example code is MIT licensed. Use of the DataGuru API is subject to the [terms of service](https://dataguru.cc/terms/).
