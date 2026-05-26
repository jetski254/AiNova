# NOVA AI

Projekt AI do klasyfikacji poziomu przetworzenia żywności na podstawie tekstu składu produktu.

## Opis
Model sieci neuronowej przewiduje klasę NOVA (1–4) na podstawie listy składników produktu spożywczego.

## Dane
Źródło danych: OpenFoodFacts  
Finalny zbiór: 4429 rekordów

## Model
W projekcie wykorzystano model tekstowy oparty na:
- TextVectorization
- Embedding
- Bidirectional LSTM
- Dense + softmax

## Wyniki
- Test accuracy: 85.1%
- Najlepiej rozpoznawana klasa: NOVA4
- Największy problem: NOVA2

## Autorzy
Amelia Szczepańska  
Patryk Pilarski  
Aleksander Fernandes
