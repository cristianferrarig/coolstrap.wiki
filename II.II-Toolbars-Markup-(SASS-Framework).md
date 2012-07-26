# Toolbars
Cualquier tipo de barra con herramientas que quieras hacer con Coolstrap debe estar construido con la etiqueta &lt;nav&gt; a la que se le agrega el atributo data-type="toolbar" para que se comporte como tal y se diferencie de un nav simple y un tabbar.

##1. Navs con un grupo de botones centrados &lt;div class="control-group autoWith"&gt; 

Para agregar un grupo de botones unidos y que permanezca centrado en la barra sin importar el ancho del viewport, estos deben estar encerrados en una etiqueta &lt;div&gt; con la clase .control-group.
Con este procedimiento cada botón se ajustará al tamaño de su contenido.

### 1.1 Botones con ícono y texto

FOTO ACA

####HTML

    <nav data-type="toolbar">
      <div class="control-group">
        <a>
          <i class="icon-facebook"></i>
          <span>Facebook</span>
        </a>
        <a>
          <i class="icon-twitter"></i>
          <span>Twitter</span>
        </a>
        <a>
          <i class="icon-comments"></i>
          <span>Comments</span>
        </a>
     </div>  
    </nav> 
    
####HAML

    %nav{"data-type" => "toolbar"}
      .control-group
        %a
          %i.icon-facebook
          %span Facebook
	%a
	  %i.icon-twitter
	  %span Twitter
	%a
	  %span Comments
	  %i.icon-comments

### 1.2 Botones de texto
 
FOTO ACA

####HTML
    <nav data-type="toolbar">
      <div class="control-group">
        <a>
          <span>Button</span>
        </a>
        <a>
          <span>Button</span>
        </a>
        <a>
          <span>Button</span>
        </a>
      </div>  
    </nav>    					

####HAML
    %nav{"data-type" => "toolbar"}
      .control-group
        %a Button
        %a Button
        %a Button

### 1.3 Botones con íconos

FOTO ACA

####HTML
    <nav data-type="toolbar">
      <div class="control-group">
        <a>
          <i class="icon-facebook"></i>
        </a>
        <a>
          <i class="icon-twitter"></i>
        </a>
        <a>
          <i class="icon-comments"></i>
        </a>
      </div>  
    </nav>    

####HAML	
    %nav{"data-type" => "toolbar"}
      .control-group
        %a 
          %i.icon-facebook
        %a 
	  %i.icon-twitter
	%a 
	  %i.icon-comments

##2. Nav con un &lt;div class="control-group autoWith"&gt;

Si queremos que el mismo .control-group se ajuste a todo el ancho del viewport es necesario también agregar la clase .autoWidth Con este procedimiento, sin importar el tamaño del viewport, el grupo de botones se expandirá a todo el ancho, distribuyendo proporcionalmente el tamaño de los botones según el tamaño del contenido que tenga cada uno.	

### 2.1 Botones con ícono y texto

FOTO ACA

####HTML

    <nav data-type="toolbar">
      <div class="control-group autoWidth">
        <a>
          <i class="icon-facebook"></i>
          <span>Facebook</span>
        </a>
        <a>
          <i class="icon-twitter"></i>
          <span>Twitter</span>
        </a>
        <a>
          <span>Comments</span>
          <i class="icon-comments"></i>
        </a>
      </div>  
    </nav>    

####HAML

    %nav{"data-type" => "toolbar"}
      .control-group.autoWidth
        %a
          %i.icon-facebook
	  %Facebook
	%a
	  %i.icon-twitter
	  %Twitter
	%a
	  %Comments
	  %i.icon-comments


### 2.2 Botones de texto
FOTO ACA

####HTML
    <nav data-type="toolbar">
      <div class="control-group autoWidth">
        <a>
          <span>Button</span>
        </a>
        <a>
          <span>Button</span>
        </a>
        <a>
          <span>Button</span>
        </a>
        <a>
          <span>Button</span>
        </a>
      </div>  
    </nav>  

####HAML

    %nav{"data-type" => "toolbar"}
      .control-group.autoWidth
        %a Button
        %a Button
        %a Button
        %a Button

### 2.3 Botones con íconos
FOTO ACA

####HTML
    <nav data-type="toolbar">
      <div class="control-group autoWidth">
        <a>
          <i class="icon-facebook"></i>
        </a>
        <a>
          <i class="icon-twitter"></i>
        </a>
        <a>
          <i class="icon-comments"></i>
        </a>
        <a>
          <i class="icon-linkedin"></i>
        </a>
      </div>  
    </nav>

####HAML

    %nav{"data-type" => "toolbar"}
      .control-group.autoWidth
    %a
      %i.icon-facebook
    %a 
      %i.icon-twitter
    %a 
      %i.icon-comments
    %a
      %i.icon-linkedin




##3. Navs con un searchbar
Este proceso es muy sencillo ya que sólo basta con con agregar la etiqueta &lt;input&gt; dentro de la etiqueta &lt;nav&gt; ajustándose al ancho total del viewport. Si se quiere agregar un botón, un ícono o cualquier otro elemento, el ancho de la barra de busqueda se ajustará automáticamente a al espacio que le quede, como se muestra en los siguientes ejemplos:

### 3.1 Searchbar a todo el ancho
FOTO ACA

####HTML 

    <nav data-type="toolbar">
      <input type="search">
    </nav>  

####HAML  

%nav{"data-type" => "toolbar"}
  %input{:type => "search"}

      
### 3.2 Searchbar con un botón
FOTO ACA

####HTML 

    <nav data-type="toolbar">
      <input type="search">
      <a>search</a>
    </nav>  

####HAML 

    %nav{"data-type" => "toolbar"}
      %input{:type => "search"}
      %a search

### 3.3 Searchbar con un ícono y un botón

FOTO ACA

####HTML 

    <nav data-type="toolbar">
      <a class="onlyIcon">
        <i class="icon-facebook"></i>
      </a>  
      <input type="search"/ >
      <a>
        <span>Search</span>
        <i></i>
      </a>  
    </nav>    

####HAML

    %nav{"data-type" => "toolbar"}
      %a.onlyIcon 
        %i.icon-facebook
      %input{:type => "search", :name => "txt"}
      %a
        %span Search
        %i.icon-search


      
##4. Botones en los lados

En muchas ocaciones se requieren botones a los lados de la barra de herramientas, en especial con fines de navegación utilizándose el clásico botón back y next. La fijación de estos a los lados dependerá principalmente del elemento que haya al centro, sin ser necesario utilizar floats en el css. Para este caso, los botones de los lados concervarán su tamaño en relación a su contenido y todo lo que esté al centro utilizará el espacio completo restante sin importar el ancho del viewport. Este elemento del centro puede ser un &lt;hgroup&gt; , un &lt;div class="control-group autoWith"&gt; o un &lt;div class="flex"&gt; para dejar el espacio vacío como se muestra en el siguiente ejemplo:

FOTO ACA

####HTML

    <nav data-type="toolbar">
      <a>back</a>
      <div class="flex"></div>
      <a>next</a>
    </nav> 

####HAML
    %nav{"data-type" => "toolbar"}
      %a back
      .flex
      %a next

### 4.1 Dos botones &lt;a&gt a los lados y un &lt;div class="control-group autoWith"&gt; al centro.

####HTML

    <nav data-type="toolbar">
      <a>Back</a>
      <div class="control-group autoWidth">
        <a>Button</a>
        <a>Button</a>
        <a>Button</a>
      <div/>
      <a>Next</a>
    </nav>  

####HAML

    %nav{"data-type" => "toolbar"}
      %a back
      .control-group.autoWidth
        %a Button
        %a Button
        %a Button
      %a next 

### 4.2 Iconos a los lados y un &lt;div class="control-group"&gt; centered.
Acá podemos apreciar como podemos utilizar botones que sólo contengan ícono en los lados agregándole la clase .onlyIcon a la etiqueta &lt;a&gt; que los envuelve.
Para que el .control-group se mantenga centrado sin expandirse a todo el ancho del viewport es necesario que esté rodeado por un &lt;div class="flex"&gt; para que siga manteniendo sus propiedades flexibles, tal como se muestra en el ejemplo:

FOTO ACA

####HTML

    <nav data-type="toolbar">
      <a class="onlyIcon">
        <i class="icon-facebook"></i>
      </a>
      <div class="flex"></div>
      <div class="control-group">
        <a>Button 1</a>
        <a>Button 2</a>
        <a>Button 3</a>
      <div/>
      <div class="flex"></divvd>
      <a class="onlyIcon">
        <i class="icon-twitter"></i>
      </a>
    </nav>  

####HAML

    %nav{"data-type" => "toolbar"}
      %a.onlyIcon
        %i.icon-facebook
      .flex
      .control-group
        %a button 1
        %a button 2
        %a button 3
      .flex 
      %a.onlyIcon 
        %i.icon-twitter
  
### 4.3 Botones separados proporcionalmente según el tamaño de su contenido con &lt;div class="flex"&gt; entre ellos

FOTO ACA

####HTML

    <nav data-type="toolbar">
      <a>Back</a>
      <div class="flex"><div/>
      <a>Button 1</a>
      <div class="flex"><div/>
      <a>Button 1</a>
      <div class="flex"><div/>
      <a>Button 1</a>
      <div class="flex"><div/>
      <a>Next</a>
    </nav>  

####HAML

    %nav{"data-type" => "toolbar"}
      %a Back
      .flex
      %a Button 1
      .flex
      %a Button 2
      .flex
      %a Button 3
      .flex
      %a Next
  

FOTO ACA


####HTML

    <nav data-type="toolbar">
      <a>
        <i></i>
        <span>button 1</span>
      </a>
      <div class="flex"><div/>
      <a>
        <i></i>
        <span>button 2</span>
      </a>
      <div class="flex"><div/>
      <a>
        <i></i>
        <span>button 3</span>
      </a>
    </nav>

####HTML


    %nav{"data-type" => "toolbar"}
      %a
        %i.icon-facebook
        %span Facebook
      .flex
      %a
        %i.icon-twitter
        %span Twitter
      .flex
      %a
        %span Comments
        %i.icon-comments



FOTO ACA

####HTML

    <nav data-type="toolbar">
      <a class="onlyIcon">
        <i></i>
      </a>
      <div class="flex"><div/>
      <a class="onlyIcon">
        <i></i>
      </a>
      <div class="flex"><div/>
      <a class="onlyIcon">
        <i></i>
      </a>
      <div class="flex"><div/>
      <a class="onlyIcon">
        <i></i>
      </a>
    </nav>      

####HAML  
        
    %nav{"data-type" => "toolbar"}
      %a.onlyIcon
        %i.icon-facebook
      .flex
      %a.onlyIcon 
        %i.icon-twitter
      .flex
      %a.onlyIcon 
        %i.icon-comments
      .flex
      %a.onlyIcon 
        %i.icon-linkedin

### 4.4 Botones a los lados con un &lt;div class="control-group"&gt; y un &lt;hgroup&gt
  centrado.
 
Este es un ejemplo de cómo puedes combinar muchas opciones y seguir obteniendo buenos resultados en el orden de los elementos. Fíjate en lo sencillo del marckup y prueba tus opciones para tu aplicación.  
Es importante usar las etiquetas correctas, como por ejemplo &lt;i&gt para los iconos. Si necesitas un grupo de textos o un título utilizas &lt;hgroup&gt o &lt;h1&gt respectivamente. Estas últimas dos tienen la propiedad de ser elásticas y centrar su contenido para conservar el layout de los elementos de una manera coherente para la aplicación en diseño.

FOTO ACA

####HTML

    <nav data-type="toolbar">
      <a>back</a>
      <hgroup></hgroup>
        <h1>Rhyboo</h1>
        <h2>The social TV</h2>
      </hgroup>
      <div class="control-group">
        <a>
          <i></i>
        <a/>
        <a>
          <i></i>
        <a/>
      </div> 
      <a>next</a> 

####HAML      

    %nav{"data-type" => "toolbar"}
      %a back
      %hgroup
        %h1 Rhyboo
        %h2 The social TV
      .control-group
        %a
          %i.icon-facebook
        %a
          %i.icon-twitter
      %a back

### 4.5 Botones en los lados y un &lt;div class="control-group"&gt; con texto y un &lt;div class="loader"&gt; que contiene una barra de progreso.

FOTO ACA

####HTML

    <nav data-type="toolbar"> 
      <a>back</a>
      <div class="content">
        <h1>Descargando 1 de 5</h1>
        <div class="loader">
          <div class="progress"></div>
        </div>
      </div>
    </nav> 

####HAML

    %nav{"data-type" => "toolbar"}
      %a back
      .content
        %h2 Descargando 1 de 5
        .loader
          .progress
      %a >


### 4.6 Dos botones a los lados y una barra de progreso

FOTO ACA

####HTML

    <nav data-type="toolbar"> 
      <a>back</a>
      <div class="content">
        <div class="loader">
          <div class="progress"></div>
        </div>
      </div>
    </nav>  

####HAML

    %nav{"data-type" => "toolbar"}
      %a back
      .content
        .loader
          .progress
      %a >
       