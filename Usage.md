# Usage

The setup process is fairly similar for all of the supported frameworks, you will just need to add required css files and use a right namespace.

- [Bootstrap](#bootstrap)
- [Material](#material)
- [Bulma](#bulma)



### Bootstrap
1. Install Bootstrap provider from nuget.
```
Install-Package Blazorise.Bootstrap
```

2. in index.html add:
```
<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/css/bootstrap.min.css" integrity="sha384-MCw98/SFnGE8fJT3GXwEOngsV7Zt27NXFoaoApmYm81iuXoPkFOJwJ8ERdknLPMO" crossorigin="anonymous">
<link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.4.1/css/all.css" integrity="sha384-5sAR7xN1Nv6T6+dT2mhtzEpVJvfS3NScPQTrOxhwjIuvcA67KV2R5Jz6kr4abQsz" crossorigin="anonymous">

<script src="https://code.jquery.com/jquery-3.3.1.slim.min.js" integrity="sha384-q8i/X+965DzO0rT7abK41JStQIAqVgRVzpbzo5smXKp4YfRvH+8abtTE1Pi6jizo" crossorigin="anonymous"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.3/umd/popper.min.js" integrity="sha384-ZMP7rVo3mIykV+2+9J3UJ46jBk0WLaUAdn689aCwoqbBJiSnjAK/l8WvCWPIPm49" crossorigin="anonymous"></script>
<script src="https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/js/bootstrap.min.js" integrity="sha384-ChfqqxuZUCnJSK3+MXmPNIyE6ZbWh2IMqE241rYiqJxyMiZ6OW/JmZQ5stwEULTy" crossorigin="anonymous"></script>
```

3. In your main _ViewImports.cshtml add:
```
@addTagHelper *, Blazorise

@using Blazorise
@using Blazorise.Bootstrap
```

4. In Startup.cs add:
```
services
    .AddBootstrapProviders()
    .AddIconProvider( IconProvider.FontAwesome );
```

### Material
Since Material CSS is based on a Bootstrap you only need to change the css and js sources. The code in __ViewImports.cshtml_ will stay the same.

1. Install Material provider from nuget.
```
Install-Package Blazorise.Material
```

2. In your index.html just add 
```
<!-- CSS -->
<!-- Add Material font (Roboto) and Material icon as needed -->
<link href="https://fonts.googleapis.com/css?family=Roboto:300,300i,400,400i,500,500i,700,700i|Roboto+Mono:300,400,700|Roboto+Slab:300,400,700" rel="stylesheet">
<link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">

<!-- Optional JavaScript -->
<!-- jQuery first, then Popper.js, then Bootstrap JS -->
<script src="https://code.jquery.com/jquery-3.3.1.slim.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.3/umd/popper.min.js"></script>
<script src="https://stackpath.bootstrapcdn.com/bootstrap/4.1.1/js/bootstrap.min.js"></script>
```
3. In Startup.cs add:
```
services
    .AddMaterialProviders()
    .AddIconProvider( IconProvider.FontAwesome );
```

### Bulma
1. Install Bulma provider from nuget.
```
Install-Package Blazorise.Bulma
```

2. in index.html add:

```
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/bulma/0.7.2/css/bulma.min.css">
<script defer src="https://use.fontawesome.com/releases/v5.3.1/js/all.js"></script>
```

3. In your main _ViewImports.cshtml add:
```
@addTagHelper *, Blazorise

@using Blazorise
@using Blazorise.Bulma
```

4. In Startup.cs add:
```
services
    .AddBulmaProviders()
    .AddIconProvider( IconProvider.FontAwesome );
```