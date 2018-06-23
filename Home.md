Welcome to the xamarin-3d wiki!
## # 1) Carga de arquivos como resources no projeto dotnet core:
Em primeiro lugar os arquivos no projeto core devem ter suas propriedades mudadas. "Build Action" deve ficar "Embedded Resources" e "Copy to Output Directory" deve ficar "Copy always".
A carga propriamente dita é com o seguinte trecho de código:
`            var assembly = IntrospectionExtensions.GetTypeInfo(typeof(MainPage)).Assembly;`
`            Stream stream = assembly.GetManifestResourceStream("Xamarin3d.shaders.simpleVertexShader.glsl");
            string text = "";
            using (var reader = new System.IO.StreamReader(stream))
            {
                text = reader.ReadToEnd();
            }
            System.Diagnostics.Debug.WriteLine(text);`