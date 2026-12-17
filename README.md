# KitobOlami

Raqamli kutubxona: kitoblarni qidirish, janr bo‘yicha saralash, sevimlilarga saqlash va [Project Gutenberg](https://www.gutenberg.org/) orqali o‘qish. Texnologiyalar: HTML, CSS, JavaScript.

## 1. Use Case diagrammasi

```mermaid
flowchart LR
    U["👤 Foydalanuvchi"]
    subgraph S["KitobOlami"]
        A(["Kitoblarni ko‘rish"])
        B(["Kitob yoki muallifni qidirish"])
        C(["Janr bo‘yicha saralash"])
        D(["Sevimlilarga qo‘shish / olib tashlash"])
        E(["Sevimlilarni ko‘rish"])
        F(["Kitob ma’lumotini ochish"])
        G(["Onlayn o‘qish"])
        H(["Tungi rejimni almashtirish"])
    end
    P["📚 Project Gutenberg"]
    U --- A
    U --- B
    U --- C
    U --- D
    U --- E
    U --- F
    U --- H
    G -. "«extend»" .-> F
    G --- P
```

## 2. Class diagrammasi

Kodda `class` ishlatilmagan, shuning uchun diagramma dasturning mantiqiy qismlarini ko‘rsatadi.

```mermaid
classDiagram
    class Book {
        +String title
        +String author
        +String genre
        +int id
        +String color
        +String description
        +String symbol
    }
    class App {
        -boolean only
        -int[] favs
        +render()
        +toggle(id)
        +show(id)
    }
    class LocalStorage {
        +getItem(key)
        +setItem(key, value)
    }
    class DetailDialog {
        +showModal()
        +close()
    }
    class ProjectGutenberg {
        <<external>>
        +ebookPage(id)
    }
    App "1" o-- "8" Book : ko‘rsatadi
    App ..> LocalStorage : kitob-favs
    App --> DetailDialog : ochadi
    DetailDialog ..> ProjectGutenberg : havola
```

## 3. Sequence diagrammasi

```mermaid
sequenceDiagram
    actor U as Foydalanuvchi
    participant A as App
    participant L as LocalStorage
    participant D as Dialog
    participant G as Project Gutenberg

    U->>A: Sahifani ochadi
    A->>L: getItem("kitob-favs")
    L-->>A: Sevimlilar ro‘yxati
    A-->>U: render()

    U->>A: Qidiradi yoki janr tanlaydi
    A-->>U: Saralangan kitoblar

    U->>A: ♡ tugmasini bosadi
    A->>A: toggle(id)
    A->>L: setItem("kitob-favs", favs)
    A-->>U: Yangilangan ro‘yxat

    U->>A: "O‘qish" tugmasini bosadi
    A->>D: show(id), showModal()
    D-->>U: Kitob ma’lumoti
    U->>D: "Onlayn o‘qish" havolasini bosadi
    D->>G: Kitob sahifasini ochadi
    G-->>U: Elektron kitob
```
