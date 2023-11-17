To create social links, create folder /app/SiteConfig. Now create a file SocialLink.php. 

```
<?php
use SilverStripe\ORM\DataObject;
use SilverStripe\SiteConfig\SiteConfig;
use SilverStripe\Forms\FieldList;
use SilverStripe\Forms\TextField;

class SocialLink extends DataObject{
    private static $db = [
        'Type' => 'Text',
        'Icon' => 'Text',
        'Link' => 'Text'
    ];

    private static $has_one = [
        'SiteConfig' => SiteConfig::class
    ];

    private static $summery_fields = [
           'Type'
    ];

    public function getCMSFields(){
        return FieldList::create(
            TextField::create('Type'),
            TextField::create('Link'),
            TextField::create('Icon')
                ->setAttribute('placeholder','example: facebook')
        );
    }
}
```
After creating above .php file now need to write another .php file called SiteConfigExtention.php and include following codes. This file should be in same folder.

```
<?php
use SilverStripe\ORM\DataExtension;
use SilverStripe\Assets\Image;
use SilverStripe\Forms\FieldList;
use SilverStripe\AssetAdmin\Forms\UploadField;
use SilverStripe\Forms\TextField;
use SilverStripe\Forms\GridField\GridField;
use SilverStripe\Forms\GridField\GridFieldConfig_RecordEditor;

class SiteConfigExtension extends DataExtension {
    private static $has_many = [
        'SocialLinks' => SocialLink::class
    ];

    public function updateCMSFields(FieldList $fields) 
    {
        $fields->addFieldToTab('Root.Social', GridField::create(
            'SocialLinks',
            'Social Links',
            $this->owner->SocialLinks(),
            GridFieldConfig_RecordEditor::create()
        ));
    }
}
```
Finally, it needs to create _config.php file app folder.

```
<?php
use SilverStripe\Security\PasswordValidator;
use SilverStripe\Security\Member;
use SilverStripe\SiteConfig\SiteConfig;

// remove PasswordValidator for Silverstripe 5.0
$validator = PasswordValidator::create();
// Settings are registered via injector configuration - see password.yml in framework
Member::set_password_validator($validator);
SiteConfig::add_extension(SiteConfigExtension::class);
```
After successfully creating above files, now needs to run <<<localhost>>>/dev/build to create database tables. Next step is to display data in webpage changing code in PageController.php file. Alter feedViewableData() method by adding code change.

```
        public function feedViewableData(HTTPRequest $request)
        {
            $viewableData = [
                'content' => $this->Content,
                'SiteConfig_SocialLinks' => $this->SiteConfig->SocialLinks()->toNestedArray()
       
            ];

            return json_encode($viewableData);
        }
```

After changing PageController, it needs change Page.jsx file as follows


```
import React, { useEffect, useState } from "react";

const Page = (props) => {

    const initialState = {
        Content: '<p></p>',
        siteConfig_SocialLinks: []
    }

    const [ Content, setContent] = useState(initialState);

    useEffect(() => {

       loadviewableData()

    }, []);

    async function loadviewableData(){
        const data = await props.fetchViewableData();
        
        if(data){
            let parsedContent = '<p></p>';
            let sociallink = '';
            console.log('DATA', data)
            if(data.content){
               parsedContent = data.content.replace(/\[image(.*)\]/, '<img $1 />');
            }

            setContent({
                Content: parsedContent,
                siteConfig_SocialLinks: data.SiteConfig_SocialLinks
            })
            
            
        }
    }

    return (
        <div>
            <div dangerouslySetInnerHTML={{__html: Content.Content}}></div>

            {Content.siteConfig_SocialLinks.length > 0 ?
                    <ul className="social_banner">
                        {
                            Content.siteConfig_SocialLinks.map((social) => { 
                              return(  <li key={social.ID}>
                                    <a href={social.Link}>{social.Type}</a>
                                </li>
                              )
                         })
                          

                        }
                    </ul>
                   :
                   ''
            }
           
        </div>
    );
}

export default Page;
```
