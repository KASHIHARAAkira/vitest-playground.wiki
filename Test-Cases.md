# OperateMariadb
This class operates MariaDB database.

## checkCardName
`checkCardName` is a method to check the card name in the argument exists or not.

### Argument
cardName: string - The card name you want to check.

### Return
Promise<boolean> - true: the card name exists, false: the card name does not exist

### Expected Error Source
- `this.connection` is undefined
- `this.connection.query("select * from cards where card_name = ?",[cardName]);`

