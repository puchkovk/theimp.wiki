There are two types of exceptions in Db:

## DbException

Thrown when an error in database occur. It get message from mysqli_error() and code from mysqli_errno().

### Usage:

    try {
        $db->select(['aa'])
            ->from('tbl')
            ->limit(10)
            ->execute();
    } catch(\Imp\Db\Exception\DbException $e) {`
        // do something`
    }

## QueryException

100. Unallowed alias. Thrown when you try to use alias in place where can`t be an alias. For example in ORDER BY clause. 
101. Wrong type of join. Thrown when you make a type in JOIN's type. 
For example, `... PIDGHT LOIN ...`. 

### Usage:

    try {
        $db->select(['aa'])
            ->from('tbl')
            ->orderBy(['tbl','t'], 'ASC')
            ->limit(10)
            ->execute();
    } catch(\Imp\Db\Exception\QueryException $e) {`
        // do something`
    }