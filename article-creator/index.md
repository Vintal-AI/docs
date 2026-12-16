---
layout: default
title: Kreator artykułów
nav_order: 3
has_children: true
permalink: /article-creator/
---

# Kreator artykułów

Osobna aplikacja do przygotowywania artykułów z agentami AI, obsługująca wiele marek, akceptacje zespołu, języki i eksporty oraz opcjonalną publikację do sklepu Magmari. Projekt ma własny interfejs, użytkowników i dane; działa niezależnie od Social Posts Managera.


## Wdrożone poprawki

[Raport po testach · 16 grudnia 2026]({{ '/article-creator/raport-2026-12-16/' | relative_url }}){: .btn .btn-primary }

20 zmian w aplikacji, decyzje redakcyjne, instrukcje dla testerów oraz scenariusze QA w JSON. Raport można też pobrać w PDF.


[Podsumowanie poprawek od 29 października do 1 listopada 2026]({{ '/article-creator/poprawki-2026-10-29-2026-11-01/' | relative_url }}){: .btn .btn-primary }

Zmiany dostępne na produkcji w wersji v43: prostsze przygotowanie marki, formularz artykułu, edytor, akceptacje, praca AI i SEO. Podsumowanie łączy poprawki według widoków i zawiera linki do ekranów aplikacji.


## Plan realizacji

MVP obejmuje jedno wdrożenie: setup nowego repozytorium i środowiska, input, tworzenie i sprawdzanie treści, akceptacje, eksport Markdown/HTML/PDF oraz opcjonalną integrację wyłącznie ze sklepem Magmari. Integracje API innych systemów są późniejszym, osobno wycenianym rozszerzeniem. Formularz, Excel, serie i języki są elementami tego samego zakresu. Planowany hosting to Fly.io, po potwierdzeniu dostępu i zasobów. Szczegółowy plan i PDF opisują agentów, źródła, poprawki oraz kryteria odbioru.

[Otwórz plan kreatora artykułów]({{ '/article-creator/plan/' | relative_url }}){: .btn .btn-primary }

[Wymagania SEO artykułów i dokument źródłowy]({{ '/article-creator/wymagania-seo/' | relative_url }}) opisują reguły dla agentów i walidatora oraz elementy wymagające uzgodnienia szerszego zakresu.

**Status:** osobna aplikacja zgodnie z wymaganiem przekazanym 23 października 2026. Zakres funkcjonalny MVP i wspólny odbiór; reguły SEO, limity, akceptacje i opcja publikacji do Magmari wymagają doprecyzowania.

## Propozycje rozwoju

[Kreator treści stron internetowych]({{ '/article-creator/kreator-tresci-stron/' | relative_url }}) pokazuje proponowany proces przygotowania treści podstron z wiedzy marki, z klikalną makietą i podglądem HTML.

Osobno można rozważyć agenta decyzyjnego korekty językowej, kolejne integracje API oraz planery serii i kampanii postów. Są to rozszerzenia poza obecną ofertą.

[Zobacz propozycje rozwoju]({{ '/article-creator/plan/#propozycje-rozwoju' | relative_url }})
