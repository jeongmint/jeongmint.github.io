---
layout: links
# multilingual page pair id, this must pair with translations of this page. (This name must be unique)
lng_pair: id_links

# publish date (used for seo)
# if not specified, site.time will be used.
#date: 2022-03-03 12:32:00 +0000

# for override items in _data/lang/[language].yml
#title: My title
#button_name: "My button"
# for override side_and_top_nav_buttons in _data/conf/main.yml
#icon: "fa fa-bath"

# seo
# if not specified, date will be used.
#meta_modify_date: 2022-03-03 12:32:00 +0000
# check the meta_common_description in _data/lang/[language].yml
#meta_description: ""

# optional
# if you enabled image_viewer_posts you don't need to enable this. This is only if image_viewer_posts = false
#image_viewer_on: true
# if you enabled image_lazy_loader_posts you don't need to enable this. This is only if image_lazy_loader_posts = false
#image_lazy_loader_on: true
# exclude from on site search
#on_site_search_exclude: true
# exclude from search engines
#search_engine_exclude: true
# to disable this page, simply set published: false or delete this file
icon: "fa fa-cube"

page_data:
  main:
    header: "만든 것"
    info: "직접 만든 것들. 눌러서 구경하기"

  category:
    - title: "Game"
      type: id_game
      color: "#4F8C6F"
    - title: "App"
      type: id_app
      color: "#6F8C4F"
    - title: "Tool"
      type: id_tool
      color: "#4F6F8C"

  list:
    - type: id_game
      title: "🐋 From. Whale"
      url: "https://from-whale.netlify.app/"
      info: "52Hz로 노래하는 고래 헤이즐의 바다 모험 게임. 설치 없이 브라우저에서 (PC · 폰)"
    - type: id_app
      title: "🌱 SCOO Camera"
      url: "https://github.com/jeongmint/scoo-camera"
      info: "사진을 찍을 때마다 마리모가 자라는 iOS 빈티지 카메라 앱"
    - type: id_tool
      title: "🧊 oky-generator"
      url: "https://github.com/jeongmint/oky-generator"
      info: "그림 한 장을 3D 메시로. 블렌더 애드온 + 로컬 TripoSR 백엔드"
    - type: id_tool
      title: "🧵 한땀"
      url: "https://github.com/jeongmint/hanttam"
      info: "한글 글자, 그림, 손그림을 자수기 PES 파일로. 브라우저 자수 편집기"

---
