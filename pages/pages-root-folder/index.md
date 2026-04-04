---
#
# Use the widgets beneath and the content will be
# inserted automagically in the webpage. To make
# this work, you have to use › layout: frontpage
#
layout: frontpage
header:
  image_fullwidth: sscs-2024-hn.jpg
widget1:
  title: "IEEE SSCS Việt Nam"
  url: '/sscs-vn/'
  image: widget-1-302x182.jpg
  text: 'Cộng đồng IEEE về mạch điện thể rắn tại Việt Nam'
widget2:
  title: "IEEE SSCS"
  url: 'https://sscs.ieee.org'
  image: widget-1-302x182.jpg
  text: 'Phục vụ các thành viên thông qua giáo dục, giao tiếp, ghi nhận, cơ hội lãnh đạo và kết nối, nhằm thúc đẩy đổi mới sáng tạo và nghiên cứu xuất sắc trong lĩnh vực mạch điện thể rắn vì lợi ích của nhân loại.'
widget3:
  title: "Tài nguyên cho thành viên IEEE SSCS"
  url: 'http://resourcecenter.sscs.ieee.org/'
  image: widget-github-303x182.jpg
  text: 'Khám phá trung tâm tài nguyên cho thành viên của IEEE SSCS. Hoàn toàn miễn phí cho thành biên; bao gồm bản ghi của các webina, khóa đào tạo ngắn hạn, hướng dẫn và bài giảng đi kèm slide'
#
# Use the call for action to show a button on the frontpage
#
# To make internal links, just use a permalink like this
# url: /getting-started/
#
# To style the button in different colors, use no value
# to use the main color or success, alert or secondary.
# To change colors see sass/_01_settings_colors.scss
#
#callforaction:
#  url: https://tinyletter.com/feeling-responsive
#  text: Inform me about new updates and features ›
#  style: alert
permalink: /index.html
#
# This is a nasty hack to make the navigation highlight
# this page as active in the topbar navigation
#
homepage: true
---

<div id="videoModal" class="reveal-modal large" data-reveal="">
  <div class="flex-video widescreen vimeo" style="display: block;">
    <iframe width="1280" height="720" src="https://www.youtube.com/embed/3b5zCFSmVvU" frameborder="0" allowfullscreen></iframe>
  </div>
  <a class="close-reveal-modal">&#215;</a>
</div>
