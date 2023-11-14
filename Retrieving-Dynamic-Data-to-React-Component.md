To configure to display CMS content inside react pages, it needs to add following code changes in PageController.php file.

`  private static $allowed_actions = [
            'feedViewableData'
        ];`

        `private static $url_handlers = [
            'fetchViewableData'=> 'feedViewableData'
        ];`

Add following method at the bottom of the file

` public function feedViewableData(HTTPRequest $request)
        {
            $viewableData = [
                'content' => $this->Content
            ];

            return json_encode($viewableData);
        }`