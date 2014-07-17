### 국회 발의 의안 워드클라우드 그리기

텍스트에서 주요 명사를 추출해 워드클라우드를 그릴 수 있다.

아래는 [동물보호법 일부개정법률안 (의안번호: 1904882)](http://pokr.kr/bill/1904882)의 [원문 텍스트](http://pokr.kr/bill/1904882/text)로 워드클라우드를 그리는 코드이다.
의안번호를 다양하게 바꿔가며 실험해보자. (ex: '1904883', 'ZZ19098' 등)

    from collections import Counter
    import urllib
    import random

    import konlpy
    from lxml import html
    import pytagcloud

    r = lambda: random.randint(0,255)
    color = lambda: (r(), r(), r())

    def get_bill_text(billnum):
        url = 'http://pokr.kr/bill/%s/text' % billnum
        response = urllib.urlopen(url).read().decode('utf-8')
        page = html.fromstring(response)
        text = page.xpath(".//div[@id='bill-sections']/pre/text()")[0]
        return text

    def get_tags(text, h, ntags=50, multiplier=10):
        nouns = h.nouns(text)
        count = Counter(nouns)
        return [{ 'color': color(), 'tag': n, 'size': c*multiplier }\
                    for n, c in count.most_common(ntags)]

    konlpy.init_jvm()
    text = get_bill_text('1904882')
    tags = get_tags(text, konlpy.Hannanum())
    pytagcloud.create_tag_image(tags, 'wordcloud.png', fontname='Nanum Gothic Coding')

> PyTagCloud는 [한국어 지원이 되는 버젼](https://github.com/e9t/PyTagCloud)을 사용해야함 (2014년 6월 11일 현재, [pull request](https://github.com/atizo/PyTagCloud/pull/19) 보내놓은 상태).

![wordcloud](https://raw.githubusercontent.com/e9t/konlpy/master/examples/wordcloud.png)



