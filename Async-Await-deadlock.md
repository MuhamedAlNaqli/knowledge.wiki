Pokusat cemo proci kroz proces deadlock-a pomocu jednog primjera.

```csharp
   public void OnButtonClick(object ob, EventArgs arg){
     var result = GetDataAsync().Result;
     txtbx.Text = result;
   }

   private async Task<string> GetDataAsync(){
     await Task.Delay(1000);
     return "hello";
   }
```

Kako u ovom primjeru dolazi do deadlock-a, step by step

1. UI thread obradjuje click event ulazi u ```OnButtonClick``` koji poziva ```GetDataAsync()``` metodu koja dalje poziva ```await Task.Delay(1000)```
2. Sa await pozivom se uhvati trenutni SyncronizationContext(UI), registruje continuation (return "hello";) te u pozadini pokrene timer operaciju u trajanju od jedne sekunde. Metoda suspendira
3. Izvrsavanje se nastavlja na mjestu gdje se pozvao GetDataAsync, tacnije poziva se .Result
4. Result blokira UI thread dok se Task ne zavrsi
5. Kada sekunda otkuca, continuation se dodaje u UI message queue gdje ceka da ga UI thread obradi
6. Time nastaje deadlock
- UI ceka task da se zavrsi
- task ceka continuation da se obradi tj ```return "hello";```
- continuation ceka UI thread da se oslobodi kako bi uzeo continuation u obradu


**SynchronizationContext** je mehanizam koji osigurava da se odredjeni kod nastavi izvrsavati na odgovarajucem threadu gdje npr za razlicite .net aplikacije imamo razlicite SynchronizationContext-e i svaki drugacije handla delegiranje posla:
- DispatcherSynchronizationContext delegira UI threadu
- WindowsFormsSynschronizationContext delegira UI threadu
- AspNetSynchronizationContext delegira threadu iz thread poola 

**Continuation** je kod koji se registruje da se izvrsi nakon odradjene await operacije