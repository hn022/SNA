---
title: "RNotebook"
output: html_document
---

```{r Gesamnetzwerk erstellen, message=FALSE, warning=FALSE, include=FALSE, paged.print=TRUE}

# Programmbibliotheken laden 
library(igraph)
library(tidygraph)
library(ggraph)
library(dplyr)

# Einlesen der Edge- und Nodelist
el <- read.csv("https://raw.githubusercontent.com/hn022/SNA/refs/heads/main/edges.csv", header=T, as.is=T, sep = ",") 
nl <- read.csv("https://raw.githubusercontent.com/hn022/SNA/refs/heads/main/nodes.csv", header=T, as.is=T, sep = ",")

# Knoten-IDs in Positionen der Node-Liste umwandeln 
el <- el%>%
  mutate(
    from = match(from, nl$id),
    to   = match(to,   nl$id)
  )

# Edge- und Nodelist zusammenführen
s <- tbl_graph(nodes = nl, edges = el, directed = FALSE)

s
```


```{r Beschreibung des Netzwerks, message=FALSE, warning=FALSE, include=FALSE, paged.print=TRUE}

gorder(s) # Anzahl der Knoten
gsize(s) # Anzahl der Kanten

count_components(s) # Komponentenanzahl

edge_density(s) # Dichte, Verhältnis tatsächliche Verbindungen zu allen möglichen 

mean_distance(s, directed = FALSE) # Durchschnittliche Pfaddistanz

diameter(s, directed = FALSE) # Durchmesser (längster kürzester Pfad)

```


```{r Degree, echo=FALSE, message=FALSE, warning=FALSE, paged.print=TRUE}

s <- s %>%
  activate(nodes) %>% # mit den Knoten arbeiten
  mutate( # erstellt eine neue Spalte Werten
    degree_total = centrality_degree(), # alle Kanten, die durch einen Knoten gehen
    closeness = centrality_closeness(), # wie nah ist ein Knoten zu allen anderen
    betweenness = centrality_betweenness() # wie stark verbindet Knoten andere im Netzwerk
    )

degree <- s %>% 
  activate(nodes) %>% 
  as_tibble() %>% # Tabelle erstellen
  arrange(desc(degree_total)) %>% # sortiert absteigend nach Degree
    slice_head(n = 3) %>% # zeigt die obersten drei Einträge der Tabelle an
    select(name, degree_total)

library(kableExtra) # extra library zur Visualisierung

degree %>% # Tabelle visualisieren 
  kable(
    caption = "Top 3 Knoten nach Degree-Wert", # Überschrift 
    col.names = c("Name","Degree"), # Tabelle anders beschriften 
    digits = 3, # auf 3 Nachkommastellen gerundet
    booktabs = TRUE # schönere Tabellenlinien 
    ) %>%
  kable_styling() 


degree_sportler <- s %>% 
  activate(nodes) %>% 
  as_tibble() %>% # Tabelle erstellen
  arrange(desc(degree_total)) %>% # sortiert absteigend nach Degree
    filter(type == 1) %>% # nur Sportler
    slice_head(n = 3) %>% # zeigt die obersten drei Einträge der Tabelle an
    select(name, degree_total)

degree_sportler %>% # Tabelle visualisieren 
  kable(
    caption = "Top 3 Sportler nach Degree-Wert", # Überschrift 
    col.names = c("Name","Degree"), # Tabelle anders beschriften 
    digits = 3, # auf 3 Nachkommastellen gerundet
    booktabs = TRUE # schönere Tabellenlinien 
    ) %>%
  kable_styling() 
```



```{r Closeness, message=FALSE, warning=FALSE, paged.print=TRUE}

closeness <- s %>% 
  activate(nodes) %>% 
  as_tibble() %>% # Tabelle erstellen
  arrange(desc(closeness)) %>% # sortiert absteigend nach Closeness
    slice_head(n = 3) %>% # zeigt die obersten drei Einträge der Tabelle an
    select(name, closeness) # nur Name und Closeness in Tabelle anzeigen

closeness %>% # Tabelle visualisieren 
  kable(
    caption = "Top 3 Knoten nach Closeness-Wert", # Überschrift 
    col.names = c("Name","Closeness"), # Tabelle anders beschriften 
    digits = 3, # auf 3 Nachkommastellen gerundet
    booktabs = TRUE # schönere Tabellenlinien 
    ) %>%
  kable_styling() 

closeness_sportler <- s %>% 
  activate(nodes) %>% 
  as_tibble() %>% # Tabelle erstellen
  arrange(desc(closeness)) %>% # sortiert absteigend nach Closeness
    filter(type == 1) %>% # nur Sportler
    slice_head(n = 3) %>% # zeigt die obersten drei Einträge der Tabelle an
    select(name, closeness) # nur Name und Closeness in Tabelle anzeigen

closeness_sportler %>% # Tabelle visualisieren 
  kable(
    caption = "Top 3 Sportler nach Closeness-Wert", # Überschrift 
    col.names = c("Name","Closeness"), # Tabelle anders beschriften 
    digits = 3, # auf 3 Nachkommastellen gerundet
    booktabs = TRUE # schönere Tabellenlinien 
    ) %>%
  kable_styling() 
```

```{r Betweenness, message=FALSE, warning=FALSE, paged.print=TRUE}

betweenness <- s %>% 
  activate(nodes) %>% 
  as_tibble() %>% # Tabelle erstellen
  arrange(desc(betweenness)) %>% # sortiert absteigend nach Betweenness
    slice_head(n = 3) %>% # zeigt die obersten drei Einträge der Tabelle an
    select(name, betweenness) # nur Name und Betweenness in Tabelle anzeigen

betweenness %>% # Tabelle visualisieren 
  kable(
    caption = "Top 3 Knoten nach Betweenness-Wert", # Überschrift 
    col.names = c("Name","Betweenness"), # Tabelle anders beschriften 
    digits = 3, # auf 3 Nachkommastellen gerundet
    booktabs = TRUE # schönere Tabellenlinien 
    ) %>%
  kable_styling() 


betweenness_sportler <- s %>% 
  activate(nodes) %>% 
  as_tibble() %>% # Tabelle erstellen
  arrange(desc(betweenness)) %>% # sortiert absteigend nach Betweenness
    filter(type == 1) %>% # nur Sportler
    slice_head(n = 3) %>% # zeigt die obersten drei Einträge der Tabelle an
    select(name, betweenness) # nur Name und Betweenness in Tabelle anzeigen

betweenness_sportler %>% # Tabelle visualisieren 
  kable(
    caption = "Top 3 Sportler nach Betweenness-Wert", # Überschrift 
    col.names = c("Name","Betweenness"), # Tabelle anders beschriften 
    digits = 3, # auf 3 Nachkommastellen gerundet
    booktabs = TRUE # schönere Tabellenlinien 
    ) %>%
  kable_styling() 
```



```{r Visualisierung Gesamtnetzwerk, fig.height=10, fig.width=14, message=TRUE, warning=TRUE, paged.print=TRUE}

set.seed(345) 

ggraph(s, layout = "kk")+ # Visualisierung mit Kamada-Kawai-Layout
  geom_edge_link(aes(color = factor(relationship)), edge_width = 0.5)+ # Kanten nach Beziehungsart einfärben 
  geom_node_point(aes(color = factor(type)), size = 3)+ # Knoten nach Typ einfärben
  geom_node_text(aes(label = name), repel = TRUE, size = 2.5)+ # Knotennamen anzeigen
  scale_color_manual( # Farben und Bezeichnungen der Knotentypen festlegen 
    values = c("1" = "#c04ad8", "2" = "#ee307a", "3" = "#f2c85f", "4" = "#ff805a"), 
    labels = c( "1" = "Sportler", "2" = "Sportart", "3" = "Marke", "4" = "Heimatland"), 
    name = "Knotentyp")+
  scale_edge_color_manual( # Farben und Bezeichnungen der Kantentypen festlegen 
    values = c("1" = "grey50", "2" = "grey30", "3" = "gray70"), 
    labels = c("1" = "zur Sportart", "2" = "zur Marke", "3" = "zum Land"), 
    name = "Beziehung der Sportler")+
  labs(title = "Gesamtnetzwerk", subtitle = "Sportler und ihre Sponsoren")+ # Titel und Untertitel hinzufügen
  theme(panel.background = element_rect(fill = "white", colour = NA), # Hintergrund des Netzwerks und der Legende weiß
    plot.background = element_rect(fill = "white", colour = NA),
    legend.background = element_rect(fill = "white", colour = NA),
    legend.key = element_rect(fill = "white", colour = NA))

```


```{r Teilnetzwerk ohne Nike/Adidas, fig.height=10, fig.width=14, message=TRUE, warning=TRUE, paged.print=TRUE}

ohne_nua <- s%>% # Teilnetzwerk ohne Nike und Adidas erstellen
  activate(nodes)%>% # aktivieren der Nodes
  filter(name!="Nike")%>% # Nike und Adidas aus Gesamtnetzwerk rausfiltern
  filter(name!="Adidas")

set.seed(345) 

ggraph(ohne_nua, layout = "kk")+ # Visualisierung mit Kamada-Kawai-Layout
  geom_edge_link(aes(color = factor(relationship)), edge_width = 0.5)+ # Kanten nach Beziehungsart einfärben 
  geom_node_point(aes(color = factor(type), size = degree_total))+ # Knoten nach Typ einfärben, Knotengrößen über den Degree-Wert bestimmt
  scale_size_continuous(name = "Degree (Anzahl der Verbindungen)")+ # Legende degree_total umbenennen 
  geom_node_text(aes(label = name), repel = TRUE, size = 2.5)+ # Knotennamen anzeigen
  scale_color_manual( # Farben und Bezeichnungen der Knotentypen festlegen 
    values = c("1" = "#c04ad8", "2" = "#ee307a", "3" = "#f2c85f", "4" = "#ff805a"), 
    labels = c( "1" = "Sportler", "2" = "Sportart", "3" = "Marke", "4" = "Heimatland"), 
    name = "Knotentyp")+
  scale_edge_color_manual( # Farben und Bezeichnungen der Kantentypen festlegen 
    values = c("1" = "grey50", "2" = "grey30", "3" = "gray70"), 
    labels = c("1" = "zur Sportart", "2" = "zur Marke", "3" = "zum Land"), 
    name = "Beziehung der Sportler")+
  labs(title = "Teilnetzwerk ohne Nike und Adidas", subtitle = "Sportler und ihre Sponsoren")+ # Titel und Untertitel hinzufügen
  theme(panel.background = element_rect(fill = "white", colour = NA), # Hintergrund des Netzwerks und der Legende weiß
    plot.background = element_rect(fill = "white", colour = NA),
    legend.background = element_rect(fill = "white", colour = NA),
    legend.key = element_rect(fill = "white", colour = NA))

```


```{r Egonetzwerk Adidas, fig.height=10, fig.width=14, message=TRUE, warning=TRUE, paged.print=TRUE}

# Adidas Knoten in ego_id speichern
ego_id <- which(
  s%>%
    activate(nodes)%>%
    pull(name)== "Adidas")

# es wird ein neuer Graph um den Knoten gebaut
ego_adidas <- s%>%
  convert(to_local_neighborhood, ego_id, order=2)


set.seed(345)

ggraph(ego_adidas, layout = "kk")+ # Visualisierung mit Kamada-Kawai-Layout
  geom_edge_link(aes(color = factor(relationship)), edge_width = 0.5)+ # Kanten nach Beziehungsart einfärben 
   geom_node_point(aes(color = factor(type)), size = 3)+ # Knoten nach Typ einfärben
  scale_size_continuous(name = "Degree (Anzahl der Verbindungen)")+ # Legende degree_total umbenennen 
  geom_node_text(aes(label = name), repel = TRUE, size = 2.5)+ # Knotennamen anzeigen
  scale_color_manual( # Farben und Bezeichnungen der Knotentypen festlegen 
    values = c("1" = "#c04ad8", "2" = "#ee307a", "3" = "#f2c85f", "4" = "#ff805a"), 
    labels = c( "1" = "Sportler", "2" = "Sportart", "3" = "Marke", "4" = "Heimatland"), 
    name = "Knotentyp")+
  scale_edge_color_manual( # Farben und Bezeichnungen der Kantentypen festlegen 
    values = c("1" = "grey50", "2" = "grey30", "3" = "gray70"), 
    labels = c("1" = "zur Sportart", "2" = "zur Marke", "3" = "zum Land"), 
    name = "Beziehung der Sportler")+
  labs(title = "Adidas Egonetzwerk 2. Ordnung", subtitle = "Sportler und ihre Sponsoren")+ # Titel und Untertitel hinzufügen
  theme(panel.background = element_rect(fill = "white", colour = NA), # Hintergrund des Netzwerks und der Legende weiß
    plot.background = element_rect(fill = "white", colour = NA),
    legend.background = element_rect(fill = "white", colour = NA),
    legend.key = element_rect(fill = "white", colour = NA))

```


```{r Egonetzwerk Nike, fig.height=10, fig.width=14, message=TRUE, warning=TRUE, paged.print=TRUE}

ego_id <- which(
  s%>%
    activate(nodes)%>%
    pull(name)== "Nike")

ego_nike <- s%>%
  convert(to_local_neighborhood, ego_id, order=2)

set.seed(345)

ggraph(ego_nike, layout = "kk")+ # Visualisierung mit Kamada-Kawai-Layout
  geom_edge_link(aes(color = factor(relationship)), edge_width = 0.5)+ # Kanten nach Beziehungsart einfärben 
   geom_node_point(aes(color = factor(type)), size = 3)+ # Knoten nach Typ einfärben
  geom_node_text(aes(label = name), repel = TRUE, size = 2.5)+ # Knotennamen anzeigen
  scale_color_manual( # Farben und Bezeichnungen der Knotentypen festlegen 
    values = c("1" = "#c04ad8", "2" = "#ee307a", "3" = "#f2c85f", "4" = "#ff805a"), 
    labels = c( "1" = "Sportler", "2" = "Sportart", "3" = "Marke", "4" = "Heimatland"), 
    name = "Knotentyp")+
  scale_edge_color_manual( # Farben und Bezeichnungen der Kantentypen festlegen 
    values = c("1" = "grey50", "2" = "grey30", "3" = "gray70"), 
    labels = c("1" = "zur Sportart", "2" = "zur Marke", "3" = "zum Land"), 
    name = "Beziehung der Sportler")+
  labs(title = "Nike Egonetzwerk 2. Ordnung", subtitle = "Sportler und ihre Sponsoren")+ # Titel und Untertitel hinzufügen
  theme(panel.background = element_rect(fill = "white", colour = NA), # Hintergrund des Netzwerks und der Legende weiß
    plot.background = element_rect(fill = "white", colour = NA),
    legend.background = element_rect(fill = "white", colour = NA),
    legend.key = element_rect(fill = "white", colour = NA))
```

```{r Egonetzwerk Nike, fig.height=10, fig.width=14, message=TRUE, warning=TRUE, paged.print=TRUE}

sportart <- s%>%
  activate(edges)%>%
  filter(relationship == 1)

sportart2 <- sportart%>%
  activate(nodes)%>%
  filter(type!=4)%>%
  filter(type!=3)


set.seed(345)

ggraph(sportart2, layout = "fr")+ # Visualisierung mit Kamada-Kawai-Layout
  geom_edge_link(aes(color = factor(relationship)), edge_width = 0.5)+ # Kanten nach Beziehungsart einfärben 
   geom_node_point(aes(color = factor(type)), size = 3)+ # Knoten nach Typ einfärben
  geom_node_text(aes(label = name), repel = TRUE, size = 2.5)+ # Knotennamen anzeigen
  scale_color_manual( # Farben und Bezeichnungen der Knotentypen festlegen 
    values = c("1" = "#c04ad8", "2" = "#ee307a"), 
    labels = c( "1" = "Sportler", "2" = "Sportart"), 
    name = "Knotentyp")+
  scale_edge_color_manual( # Farben und Bezeichnungen der Kantentypen festlegen 
    values = c("1" = "grey50"), 
    labels = c("1" = "zur Sportart"), 
    name = "Beziehung der Sportler")+
  labs(title = "Nike Egonetzwerk 2. Ordnung", subtitle = "Sportler und ihre Sportarten")+ # Titel und Untertitel hinzufügen
  theme(panel.background = element_rect(fill = "white", colour = NA), # Hintergrund des Netzwerks und der Legende weiß
    plot.background = element_rect(fill = "white", colour = NA),
    legend.background = element_rect(fill = "white", colour = NA),
    legend.key = element_rect(fill = "white", colour = NA))
```

