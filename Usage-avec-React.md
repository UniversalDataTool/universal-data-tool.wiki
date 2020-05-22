En premier lieu, installe le projet universal-data-tool dans ton projet react.

```bash
npm install universal-data-tool
```

Par la suite, importe la composante `UniversalDataViewer`...

```javascript
import React from "react"
import UniversalDataViewer from "universal-data-tool/components/UniversalDataViewer"

export default () => (
  <UniversalDataViewer
    hideHeader // optional default: false (show header)

    // oha is where you put your UDT formatted object
    // Read more about this format here:
    // https://github.com/UniversalDataTool/udt-format
    oha={{
      interface: { type: "..." },
      taskData: [/* ... */],
      // ...
    }}

    // when data is saved this is called
    onSaveTaskOutputItem={(dataIndex, response) => {
      // do something
    }}
  />
)
```