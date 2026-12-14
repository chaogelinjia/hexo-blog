---
title: 音乐
date: 2025-11-24 13:44:58
type: "music"
aplayer: true
top_img: /img/music-bg.jpg
---

{% note info no-icon %}
写代码、读论文与日常放松时常听的音乐。
{% endnote %}

### 🎧 循环播放的歌单

<div id="aplayer-page"></div>
<script data-pjax>
(function () {
  function initPagePlayer() {
    var el = document.getElementById('aplayer-page');
    if (!el || !window.APlayer || el.classList.contains('aplayer')) return;
    if (window._pageAplayer) {
      try { window._pageAplayer.destroy(); } catch (e) {}
    }
    window._pageAplayer = new APlayer({
      container: el,
      narrow: false,
      autoplay: false,
      mutex: true,
      theme: '#49b1f5',
      loop: 'all',
      order: 'list',
      preload: 'metadata',
      listMaxHeight: '340px',
      audio: [
        {
          name: 'The truth that you leave',
          artist: 'Pianoboy高至豪',
          url: '/music/audio/the-truth-that-you-leave.mp3',
          cover: '/img/music-bg.jpg'
        },
        {
          name: '七里香',
          artist: '周杰伦',
          url: encodeURI('/music/audio/周杰伦 - 七里香.flac'),
          cover: '/img/music-bg.jpg'
        },
        {
          name: '一点点',
          artist: '周杰伦',
          url: encodeURI('/music/audio/周杰伦 - 一点点.flac'),
          cover: '/img/music-bg.jpg'
        },
        {
          name: '你听得到',
          artist: '周杰伦',
          url: encodeURI('/music/audio/周杰伦 - 你听得到.FLAC'),
          cover: '/img/music-bg.jpg'
        },
        {
          name: '牛仔很忙',
          artist: '周杰伦',
          url: encodeURI('/music/audio/周杰伦 - 牛仔很忙.flac'),
          cover: '/img/music-bg.jpg'
        }
      ]
    });
    if (window.btf && typeof window.btf.addGlobalFn === 'function') {
      window.btf.addGlobalFn('pjaxSend', function () {
        if (window._pageAplayer) {
          try { window._pageAplayer.destroy(); } catch (e) {}
          window._pageAplayer = null;
        }
      }, 'destroyPageAplayer');
    }
  }
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', initPagePlayer);
    window.addEventListener('load', initPagePlayer);
  } else {
    initPagePlayer();
  }
})();
</script>
