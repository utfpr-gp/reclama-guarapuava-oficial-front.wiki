Directory where the dialog is

```
  | shared |
           | component
                       | dialog
```

inside your component Typescript 

```typescript
  constructor(private dialog: MatDialog){}
  
  openDialog(title: string, message: string, confirmBtn: string) {
    const dialog = this.dialog.open(DialogComponent, {
      width: '250px',
      data: {title: title, message: message, confirmButton: confirmBtn}
    });

    dialog.afterClosed().subscribe(result => {
    });
  }
```

inside `result` you can take result from the user