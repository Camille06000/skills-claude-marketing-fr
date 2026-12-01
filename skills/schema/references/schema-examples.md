# Exemples de balisage Schema

Exemples JSON-LD complets pour les types de schema courants. Les exemples sont adaptés à la France (euros, adresse et téléphone français, fuseau horaire de Paris).

## Sommaire
- Organization
- WebSite (identité du site)
- Article / BlogPosting
- Product
- SoftwareApplication
- FAQPage
- HowTo
- BreadcrumbList
- LocalBusiness
- Event
- Plusieurs types de schema
- Exemple de mise en œuvre (Next.js)

## Organization

Pour la page d'accueil ou la page « À propos » d'une entreprise ou d'une marque.

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Société Exemple",
  "url": "https://exemple.fr",
  "logo": "https://exemple.fr/logo.png",
  "sameAs": [
    "https://x.com/exemple",
    "https://linkedin.com/company/exemple",
    "https://facebook.com/exemple"
  ],
  "contactPoint": {
    "@type": "ContactPoint",
    "telephone": "+33-4-00-00-00-00",
    "contactType": "customer service",
    "availableLanguage": "French"
  }
}
```

---

## WebSite (identité du site)

Pour la page d'accueil et l'identité du site. Google a retiré le champ de recherche associé aux liens de site en novembre 2024 ; ajouter `SearchAction` ne le fera pas revenir. Garde un balisage `WebSite` utile pour le nom du site. Voir l'[annonce sur le champ de recherche](https://developers.google.com/search/blog/2024/10/sitelinks-search-box).

```json
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "Exemple",
  "url": "https://exemple.fr"
}
```

---

## Article / BlogPosting

Pour les articles de blog et les actualités.

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Comment mettre en place un balisage schema",
  "image": "https://exemple.fr/image.jpg",
  "datePublished": "2026-01-15T08:00:00+01:00",
  "dateModified": "2026-01-20T10:00:00+01:00",
  "author": {
    "@type": "Person",
    "name": "Jeanne Dupont",
    "url": "https://exemple.fr/auteurs/jeanne"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Société Exemple",
    "logo": {
      "@type": "ImageObject",
      "url": "https://exemple.fr/logo.png"
    }
  },
  "description": "Un guide complet pour mettre en place un balisage schema...",
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://exemple.fr/guide-schema"
  }
}
```

---

## Product

Pour les fiches produit (e-commerce ou SaaS). Le prix s'écrit avec un point décimal, même en France (`"99.99"`, pas `"99,99"`).

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Widget Premium",
  "image": "https://exemple.fr/widget.jpg",
  "description": "Notre widget le plus vendu, pour les professionnels",
  "sku": "WIDGET-001",
  "brand": {
    "@type": "Brand",
    "name": "Exemple"
  },
  "offers": {
    "@type": "Offer",
    "url": "https://exemple.fr/produits/widget",
    "priceCurrency": "EUR",
    "price": "99.99",
    "availability": "https://schema.org/InStock",
    "priceValidUntil": "2026-12-31"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.8",
    "reviewCount": "127"
  }
}
```

---

## SoftwareApplication

Pour les pages produit SaaS et les pages de présentation d'application.

```json
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "Appli Exemple",
  "applicationCategory": "BusinessApplication",
  "operatingSystem": "Web, iOS, Android",
  "offers": {
    "@type": "Offer",
    "price": "0",
    "priceCurrency": "EUR"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.6",
    "ratingCount": "1250"
  }
}
```

---

## FAQPage

Pour une foire aux questions visible, quand un système a besoin de la sémantique Schema.org. Les résultats enrichis FAQ de Google ont été retirés en mai 2026 ; cet exemple ne peut pas activer de résultats dépliables dans Google. Utilise le validateur Schema.org pour valider le vocabulaire, et ne considère pas l'absence de détection dans le test des résultats enrichis comme un échec. Voir les [mises à jour de la documentation de Google](https://developers.google.com/search/updates).

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Qu'est-ce que le balisage schema ?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Le balisage schema est un vocabulaire de données structurées qui aide les moteurs de recherche à comprendre votre contenu..."
      }
    },
    {
      "@type": "Question",
      "name": "Comment mettre en place un schema ?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "L'approche recommandée est d'utiliser le format JSON-LD, en plaçant le script dans l'en-tête de la page..."
      }
    }
  ]
}
```

---

## HowTo

Pour les contenus pédagogiques et les tutoriels, quand un système a besoin de la sémantique Schema.org. Google a retiré les résultats enrichis HowTo en septembre 2023 ; cet exemple ne rétablit pas cet affichage. Voir l'[annonce du retrait](https://developers.google.com/search/blog/2023/08/howto-faq-changes).

```json
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "Comment ajouter un balisage schema à votre site",
  "description": "Un guide pas à pas pour mettre en place un schema JSON-LD",
  "totalTime": "PT15M",
  "step": [
    {
      "@type": "HowToStep",
      "name": "Choisir le type de schema",
      "text": "Identifiez le type de schema adapté au contenu de votre page...",
      "url": "https://exemple.fr/guide#etape1"
    },
    {
      "@type": "HowToStep",
      "name": "Rédiger le JSON-LD",
      "text": "Créez le balisage JSON-LD en suivant les spécifications de schema.org...",
      "url": "https://exemple.fr/guide#etape2"
    },
    {
      "@type": "HowToStep",
      "name": "L'ajouter à la page",
      "text": "Insérez la balise script dans la section head de votre page...",
      "url": "https://exemple.fr/guide#etape3"
    }
  ]
}
```

---

## BreadcrumbList

Pour toute page avec un fil d'Ariane.

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Accueil",
      "item": "https://exemple.fr"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "Blog",
      "item": "https://exemple.fr/blog"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "Guide SEO",
      "item": "https://exemple.fr/blog/guide-seo"
    }
  ]
}
```

---

## LocalBusiness

Pour les pages d'établissement d'un commerce local. Les jours de la semaine restent en anglais : ce sont des valeurs attendues par Schema.org.

```json
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Café Exemple",
  "image": "https://exemple.fr/cafe.jpg",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "12 rue de la République",
    "addressLocality": "Grenoble",
    "addressRegion": "Auvergne-Rhône-Alpes",
    "postalCode": "38000",
    "addressCountry": "FR"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": "45.1885",
    "longitude": "5.7245"
  },
  "telephone": "+33-4-00-00-00-00",
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "08:00",
      "closes": "18:00"
    }
  ],
  "priceRange": "€€"
}
```

Conseil : quand un sous-type plus précis existe (par exemple `Restaurant`, `Dentist`, `HairSalon`, `Plumber`), utilise-le à la place de `LocalBusiness`.

---

## Event

Pour les pages d'événement, les webinaires, les conférences.

```json
{
  "@context": "https://schema.org",
  "@type": "Event",
  "name": "Conférence annuelle du marketing",
  "startDate": "2026-06-15T09:00:00+02:00",
  "endDate": "2026-06-15T17:00:00+02:00",
  "eventAttendanceMode": "https://schema.org/OnlineEventAttendanceMode",
  "eventStatus": "https://schema.org/EventScheduled",
  "location": {
    "@type": "VirtualLocation",
    "url": "https://exemple.fr/conference"
  },
  "image": "https://exemple.fr/conference.jpg",
  "description": "Rejoignez-nous pour notre conférence annuelle du marketing...",
  "offers": {
    "@type": "Offer",
    "url": "https://exemple.fr/conference/billets",
    "price": "199",
    "priceCurrency": "EUR",
    "availability": "https://schema.org/InStock",
    "validFrom": "2026-01-01"
  },
  "performer": {
    "@type": "Organization",
    "name": "Société Exemple"
  },
  "organizer": {
    "@type": "Organization",
    "name": "Société Exemple",
    "url": "https://exemple.fr"
  }
}
```

---

## Plusieurs types de schema

Combine plusieurs types de schema avec @graph.

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://exemple.fr/#organization",
      "name": "Société Exemple",
      "url": "https://exemple.fr"
    },
    {
      "@type": "WebSite",
      "@id": "https://exemple.fr/#website",
      "url": "https://exemple.fr",
      "name": "Exemple",
      "publisher": {
        "@id": "https://exemple.fr/#organization"
      }
    },
    {
      "@type": "BreadcrumbList",
      "itemListElement": [...]
    }
  ]
}
```

---

## Exemple de mise en œuvre (Next.js)

```jsx
export default function ProductPage({ product }) {
  const schema = {
    "@context": "https://schema.org",
    "@type": "Product",
    name: product.name,
    // ... autres propriétés
  };

  return (
    <>
      <Head>
        <script
          type="application/ld+json"
          dangerouslySetInnerHTML={{ __html: JSON.stringify(schema).replace(/</g, '\\u003c') }}
        />
      </Head>
      {/* Contenu de la page */}
    </>
  );
}
```

Quand le JSON-LD est inséré en HTML brut, l'échappement JSON seul n'empêche pas une chaîne de produit contenant une balise de fermeture de script de terminer l'élément. Échappe chaque `<` du JSON sérialisé en `<`, comme dans l'exemple ci-dessus ; l'analyse du JSON restitue le texte d'origine du produit. Fais-le au moment de l'insertion dans le HTML, sans supprimer de caractères légitimes dans les données sources. Voir le [guide JSON-LD de Next.js](https://nextjs.org/docs/app/guides/json-ld).
