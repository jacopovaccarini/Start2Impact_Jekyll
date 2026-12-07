---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: home
---

![Obiettivo 7](assets/img/obiettivo_7.jpg "Obiettivo 7")

l'Agenda 2030 per lo Sviluppo Sotenibile è un programma d'azione per le persone, il pianeta e la prosperità sottoscritto nel settembre 2015 dai governi dei 193 Paesi membri dell'ONU. Essa ingloba 17 Obiettivi per lo Sviluppo Sostenibile in un grande programma d'azione. L'avvio degli Obiettivi ha coinciso con l'inizio del 2016, guidando il mondo sulla strada da percorrere nell'arco dei prossimi 15 anni: i paesi infatti, si sono impegnati a raggiungerli entro il 2030.

Questo blog è incentrato su uno degli obiettivi, l'Obiettivo 7: Assicurare a tutti l'accesso a sistemi di energia economici, affidabili, sostenibili e moderni. [Clicca qui per andare al blog](/blog)
<br>

# Categorie
<ul>
  {%- for category in site.categories -%}
    <li>
      <a href="/blog/{{ category.name }}">{{ category[0] }}</a>
    </li>
  {%- endfor -%}
</ul>
<br>

# Articoli recenti
<ul>
  {%- for post in site.posts limit: 4 -%}
    <li>
      <a href="{{ post.url }}">{{ post.title }}</a>
    </li>
  {%- endfor -%}
</ul>
<br>

# Chi siamo
L’energia è un elemento centrale per quasi tutte le sfide e le opportunità più importanti che il mondo si trova oggi ad affrontare. Che sia per lavoro, sicurezza, cambiamento climatico, produzione alimentare o aumento dei redditi, l’accesso all’energia è essenziale. L’energia sostenibile è un’opportunità – trasforma la vita, l’economia e il pianeta. Il Segretario Generale ONU Ban Ki-moon è stato iniziatore dell’iniziativa Energia Rinnovabile per Tutti (Sustainable Energy for All) per assicurare l’accesso universale ai servizi energetici moderni, migliorare l’efficienza energetica e accrescere l’uso di risorse rinnovabili.
<br>
