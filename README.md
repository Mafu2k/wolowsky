# Wolowsky

Dwujęzyczna (polska i angielska) strona firmowa biura Wolowsky Sp. z o.o., które projektuje
rurociągi i instalacje przemysłowe.

## Zawartość strony

- hero z opisem firmy i odnośnikami do portfolio oraz kontaktu,
- zarząd: karty osób, a po kliknięciu okno z doświadczeniem i uprawnieniami
  (zamykane przyciskiem, kliknięciem w tło albo klawiszem Escape),
- zespół i jego role,
- portfolio realizacji, między innymi rafineria, terminal LNG, elektrociepłownia i zakład chemiczny,
- dane kontaktowe i formularz.

Przełącznik języka zmienia teksty bez przeładowania strony: każdy element
ma tłumaczenie w atrybucie `data-en`. Formularz kontaktowy na razie tylko pokazuje
potwierdzenie i nie wysyła wiadomości.

## Technologie

HTML, Tailwind CSS (CDN) i własne style w `styles.css`. Animacje wejścia i przy przewijaniu
korzystają z GSAP i ScrollTrigger (`animations.js`).

## Uruchomienie lokalne

Strona jest statyczna, wystarczy dowolny serwer plików:

```bash
python -m http.server 8000
```

Następnie należy otworzyć http://localhost:8000.
