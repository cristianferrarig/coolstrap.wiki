Las barras de navegación &lt;nav&gt; en Coolstrap soportan cualquier tipo de botón &lt;a&gt; se encuentre este en dentro de una lista o no. 
Las barras de navegación, al igual que los header tienen una altura default de 44px, pero también está la posibilidad de convertirlas en un tabbar más alto que pueda soportar la incorporación de íconos y texto. Esto suele darse en los footers. Para convertir un &lt;nav&gt; en un tabbar es necesario agregarle el atributo  data-type="tabbar" Estirándose a la altura default de esta barra que es de 50px y permitiendo el adecuado comportamiento de ubicación en los elementos en su interior.

## Navigation bars
### 1. Navs fuera del &lt;article&gt;
Un &lt;nav&gt; puede encontrarse también fuera del &lt;article&gt; e incluso fuera del &lt;section&gt; y quedar adherida al header.
### &lt;nav&gt; sin &lt;ul&gt; y con botones de texto en su interior.
FOTO ACA

####HTML

    <nav> 
      <a>Button 1</a> 
      <a>Button 2</a> 
      <a>Button 3</a> 
      <a>Button 4</a> 
    </nav> 

####HAML

    %nav
      %a button 1
      %a button 2
      %a button 3
      %a button 4

### 2. &lt;nav&gt; sin &lt;ul&gt; y con botones de texto e ícono en su interior. 
El texto puede estar envuelto en una etiqueta &lt;span&gt; o suelto, aunque con esta última opción el texto pierde sus márgenes laterales.
FOTO ACA

####HTML

    <nav>
      <a>
        <i></i>
        <span>button 1</span>
      </a>
      <a>
        <i></i>
        <span>button 2</span>
      </a>
      <a>
        <span>button 3</span>
        <i></i>
      </a>
      <a>
        <span>button 4</span>
        <i></i>
      </a>
    </nav>	

####HAML

    %nav
      %a
        %i.icon-facebook
        %span Facebook
      %a
        %i.icon-twitter
        %span Twitter
      %a
        %span Comments
        %i.icon-comments
      %a
        %span Linkedin
        %i.icon-linkedin

### 3. &lt;nav&gt; sin &lt;ul&gt; y botones con ícono en su interior
FOTO ACA

####HTML	

    <nav>
      <a>
        <i></i>
      </a>
      <a>
        <i></i>
      </a>
      <a>
        <i></i>
      </a>
      <a>
        <i></i>
      </a>
    </nav>

####HAML

    %nav
      %a
	%i.icon-facebook
      %a
        %i.icon-twitter
      %a
        %i.icon-comments
      %a
        %i.icon-linkedin

##Tabbars

Recuerda que a los &lt;nav&gt; debes agregarle el atributo data-type="tabbar" 


### 1. Tabbar con &lt;ul&gt; y botones de texto en su interior

FOTO ACA

####HTML 

    <nav data-type="tabbar">
      <ul>
        <li>
          <a>button 1</a>
        </li>
        <li>
          <a>button 2</a>
        </li>
        <li>
          <a>button 3</a>
        </li>
        <li>
          <a>button 4</a>
        </li>
      </ul>
    </nav>

####HAML

    %nav{"data-type" => "tabbar"}
      %ul
        %li
          %a button 1
        %li
          %a button 2
        %li
          %a button 3
        %li
          %a button 4

### 2. Tabbar sin &lt;ul&gt; en su interior y con botones de texto

FOTO ACA

####HTML

    <nav data-type="tabbar"> 
      <a>button 1</a>
      <a>button 2</a>
      <a>button 3</a>
      <a>button 4</a>
    </nav>		
 
####HAML

    %nav{"data-type" => "tabbar"}
      %a button 1
      %a button 2
      %a button 3
      %a button 4

### 3. Tabbar con &lt;ul&gt; y botones con ícono en su interior.

FOTO ACA

####HTML

    <nav data-type="tabbar">
      <ul>
        <li>
          <a>
            <i></i>
          </a>
        </li>
        <li>
          <a>
            <i></i>
          </a>
        </li> 
        <li>
          <a>
            <i></i>
          </a>
        </li>
        <li>
          <a>
            <i></i>
          </a>
        </li>
      </ul>
    </nav>				

####HAML

    %nav{"data-type" => "tabbar"}
      %ul
        %li
          %a
            %i.icon-facebook
        %li
          %a
            %i.icon-twitter
        %li
          %a
            %i.icon-comments
        %li
          %a
            %i.icon-linkedin


### 4. Tabbar sin &lt;ul&gt; y con íconos en los botones

FOTO ACA

####HTML

    <nav data-type="tabbar"> 
      <a>
        <i></i>
      </a>
      <a>
        <i></i>
      </a>
      <a>
        <i></i>
      </a>
      <a>
        <i></i>
      </a>
    </nav>	

####HAML

    %nav{"data-type" => "tabbar"}
      %a
        %i.icon-facebook
      %a
        %i.icon-twitter
      %a
        %i.icon-comments
      %a
        %i.icon-linkedin

### 5. Tabbar con &lt;ul&gt; y botones con ícono y texto

FOTO ACA

####HTML
    <nav data-type="tabbar">
      <ul>
        <li>
          <a>
            button 1
            <i></i>
          </a> 
        </li>
        <li>
          <a>
            button 2
            <i></i>
          </a>
        </li>
        <li>  
          <a>
            button 3
            <i></i>
          </a>
        </li>
        <li>  
          <a>
            button 4
            <i></i>
          </a>   
        </li>
      </ul>
    </nav>					

####HAML

    %nav{"data-type" => "tabbar"}
      %ul
        %li
          %a
            %i.icon-facebook
            Facebook
        %li
          %a
            %i.icon-twitter
            Twitter
        %li
          %a
            %i.icon-comments
            Comments
        %li
          %a
            %i.icon-linkedin
            Linkedin

### 6. Tabbar sin &lt;ul&gt; y con botones de texto

FOTO ACA

###HTML

    <nav data-type="tabbar">
      <a>
        <i></i>
        button 1
      </a>
      <a>
        <i></i>
        button 2
      </a> 
      <a>
        <i></i>
        button 3
      </a> 
      <a>
        <i></i>
        button 4
      </a>  
    </nav>				

###HAML

    %nav{"data-type" => "tabbar"}
      %a
        %i.icon-facebook
        Facebook
      %a
        %i.icon-twitter
        Twitter
      %a
        %i.icon-comments
        Comments
      %a
        %i.icon-linkedin
        Linkedin

