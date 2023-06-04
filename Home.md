Welcome to the AndresAvr3qa-Project_Repo_Semana11_AppStreams wiki!

Descripción Relaciones:

### 1. Aplicacion -> Plataforma: 
1.1 Agregación, ya que la aplicación puede existir sin Plataformas aún. Las cuales se irían agregando a necesidad
1.2 Una Aplicación puede llegar a tener varias plataformas.
1.3 Las plataformas en cambio solo están vinculadas a 1 aplicación.

### 2. Plataforma -> Canal:
2.1 Agregación, ya que la plataforma puede existir sin canales. Los canales se irán agregando a necesidad.
2.2 Una Plataforma puede tener muchos canales
2.3 Un Canal está vinculado a una plataforma en específico. Aún si el "mismo" canal se crea en una plataforma diferente, cada plataforma crea el canal según sus propios criterios.

### 3. Canal -> Streamer
3.1 Composición: Un Streamer necesita de un Canal para existir
3.2 Un streamer puede llegar a tener múltiples canales, o almenos 1
3.3 Un canal tiene necesariamente un único Streamer.

### 4. Canal -> Stream
4.1 Composición: Un canal está compuesto de una colección de Streamings. Sin Canal, no se pueden generar Streams
4.2 Un Canal puede tener múltiples Streamings
4.3 Un Stream le pertenece a un único canal.

### 5. Stream -> Categorías
5.1 Agregación: A un stream se le pueden agregar categorías según criterio.
5.2 Un Stream puede tener 1 o varias categorías.
5.3 Una Categoría puede estar asignada a múltiples streams



![Modelado app Streamings](https://github.com/AndresAvr3qa/AndresAvr3qa-Project_Repo_Semana11_AppStreams/assets/80979821/b0e1133a-857a-4933-ba84-cc0d236564df)
