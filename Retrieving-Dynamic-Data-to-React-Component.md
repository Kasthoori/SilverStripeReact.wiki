To configure to display CMS content inside react pages, it needs to add following code changes in PageController.php file.

```  private static $allowed_actions = [
            'feedViewableData'
        ];

  private static $url_handlers = [
            'fetchViewableData'=> 'feedViewableData'
        ];
```

Add following method at the bottom of the file

```  public function feedViewableData(HTTPRequest $request)
        {
            $viewableData = [
                'content' => $this->Content
            ];
      return json_encode($viewableData);
     }
```

In index.jsx file need to create following function and result need to pass as props to Page.jsx

```async function fetchViewableData(){
    try{
        const path = document.location.pathname === '/' ? `${document.location}home` : document.location;
        const response = await fetch(`${path}/fetchViewableData`, {
            method: 'GET',
            headers: {'Content-Type': 'application/json'}
        });

        const body = await response.text();
        const result = JSON.parse(body);
        console.log('RESULT', result);
        return result;

    }catch(error) {
        console.log(error);
    }
}

const rootElement = document.getElementById("react-entry");
const root = createRoot(rootElement);

root.render(
      <Page fetchViewableData={fetchViewableData} />
  );
```
