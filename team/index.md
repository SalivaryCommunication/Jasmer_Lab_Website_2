---
title: Team
nav:
  order: 3
  tooltip: About our team
---

# {% include icon.html icon="fa-solid fa-users" %}Team

We are the **EPIC (Epithelial Pathobiology and Immune Crosstalk) for Salivary Research Lab** at the University of Louisville School of Dentistry. Our team of postdoctoral fellows, dental students, and undergraduate researchers works together to decode how epithelial and immune cells communicate in salivary gland health and disease.

{% include section.html %}

## Principal Investigator

{% include list.html data="members" component="portrait" filter="role == 'pi'" %}

{% include section.html %}

## Lab Members

{% include list.html data="members" component="portrait" filter="role != 'pi'" %}

{% include section.html background="images/background.jpg" dark=true %}

## Join Our Team

We are always looking for curious, motivated postdoctoral fellows, graduate students, dental students, and undergraduate researchers to join the EPIC Lab.

{%
  include button.html
  link="contact"
  text="Get in touch"
  icon="fa-solid fa-arrow-right"
  flip=true
%}

{% include section.html %}

{% capture content %}

{% include figure.html image="images/photo.jpg" %}
{% include figure.html image="images/photo.jpg" %}
{% include figure.html image="images/photo.jpg" %}

{% endcapture %}

{% include grid.html style="square" content=content %}
