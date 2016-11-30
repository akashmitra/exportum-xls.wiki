# Exportum-xls
## Description: 
Angular Projects needs to export their json to xls. This would help them achieve the same with minimum burn. This project is a fork of alasql. Thanks to Andrey for the amazing JS SQL API.

Now how exactly you can use this.

**************Step1:************** 
Include the js exportumxls.min.js in your html page.

**************Step2:**************
Include the service 'ExporTo' to your controller. And call in the method 'xlsx'

For e.g. ExporTo.xlsx(options);

**************Step3:**************
Now what are the options. For the time being xlsx version doesnt go pretty well with the options of colors and stuffs, while xls does. However, Chrome has some problems with xls. Working on this and will fix it later as time permits.

### ### ### ### type

                type: 'xlsx',
                data: $scope.items,
                filename: $scope.filename,
                sheetid: $scope.filename,
                headers: true,
                columns: [
                    {columnid: 'name', title: 'Name'},
                    {columnid: 'email', title: 'Email'},
                    {columnid: 'dob', title: 'Birthday'}
                ]
            }



