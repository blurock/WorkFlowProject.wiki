### DbaseKeyword: This is what is used in fetching an item in the database:
```
%% DbaseKeyword
     DbaseKeyword 101 dbasekeyword
        0 The size of the Keyword
          INT Size Create
        1 The keyword itself
          CHAR KeyWord Pointer Create Array=Size
     DONE
```

### DbaseKeyword -> datum -> gdbm_store
```
datum *key, *datset;
     INT ret;
     
     key = AllocateDatum;
     key->dsize = keyword->Size;
     key->dptr  = keyword->KeyWord;
     
     datset = MakeDatumElement(link);
     
     ret = gdbm_store((GDBM_FILE) info->File,
		      *key,
		      *datset,
		      (int) flag);
```


### SearchKeyInfo *FindKeyTypeFromID

```
SetOfSearchKeys 103 setofsearchkeys
   0 The allocated number of search keys
     INT NumberOfAllocatedKeys Create
   1 The number of filled in keys
     INT NumberOfKeys Create
   2 The keys 
     SingleSearchKey Keys Pointer Create Array=NumberOfKeys
   DONE
```

## Fetching an element with a key
* `DataBaseInformation`: Dependent on structure type, like molecule
* `DataBaseInformation -> SetOfSearchKeyTypes`: The set of search types with the structure
* `SetOfSearchKeyTypes -> SearchKeyInfo`: There can be several keys for a given structure `SearchKeyInfo` is the chosen type
* `SearchKeyInfo -> SetOfSearchKeys`: This is the set of keys of this type
* `SetOfSearchKeys -> SingleSearchKey`: This is the match of the original key to search
* `SingleSearchKey -> DbaseKeyword`: The key to use to access the database

###  DataBaseInformation -> (keytypes = dinfo->Keys->KeyTypes;) -> SetOfSearchKeyTypes
```
     DataBaseInformation 101 databaseinformation
        0 The filename root
          STRING FilenameRoot Pointer Create
        1 The Directory of the database
          STRING Directory Pointer Create
        4 Element Write conversion
          FUNCTION WriteConversion Create Return=void
        5 Element Read conversion
          FUNCTION ReadConversion Create Return=INT
        6 Database File Information
          VOID File Create
        7 Database Key Information
          SetOfSearchKeyTypes Keys Pointer Create
        8 The allocate element routine
          FUNCTION AllocateElement Create Return=VOID
        3 Routine to Free element
          FUNCTION FreeElement Create Return=void
        DONE
```
### Find SearchKeyInfo in SetOfSearchKeyTypes (using id such as DB_ID_SEARCH)
```
SearchKeyInfo *FindKeyTypeFromID
	  keytypes = dinfo->Keys->KeyTypes;
	  done = 0;
	  count = 0;
	  while(done == 0 && count < dinfo->Keys->NumberOfKeyTypes)
	       {
	       if(keytypes->ID == id)
		    done = keytypes;
	       keytypes++;
	       count++;
	       }
	  }
     else
	  done = 0;

```
### SetOfSearchKeyTypes

```
SetOfSearchKeyTypes 105 setofsearchkeytypes
   0 The number of Allocated Keys
     INT NumberOfAllocatedKeys Create
   1 The Number of Keys Types
     INT NumberOfKeyTypes Create
   2 The set of key types
     SearchKeyInfo KeyTypes Pointer Create Array=NumberOfKeyTypes
   DONE
```

### SearchKeyInfo
```
SearchKeyInfo 104 searchkeyinfo
   0 The initial number of keys allocated
     INT InitialAllocation Create
   1 The incremental allocation
     INT AllocationIncrement Create
   2 The set of keys
     SetOfSearchKeys Keys Pointer Create
   4 Routine to fill in keyword
     FUNCTION InsertKey Create Return=void
   DONE

```

```
SingleSearchKey 102 singlesearchkey
   0 The Database key
     DbaseKeyword DBKey Pointer Create
   1 The Search Keyword
     DbaseKeyword Search Pointer Create
   DONE
```

```
SetOfSearchKeys 103 setofsearchkeys
   0 The allocated number of search keys
     INT NumberOfAllocatedKeys Create
   1 The number of filled in keys
     INT NumberOfKeys Create
   2 The keys 
     SingleSearchKey Keys Pointer Create Array=NumberOfKeys
   DONE
```
### SingleSearchKey
```
SingleSearchKey 102 singlesearchkey
   0 The Database key
     DbaseKeyword DBKey Pointer Create
   1 The Search Keyword
     DbaseKeyword Search Pointer Create
   DONE
```

### dbkey = GetCorrespondingDBKey(DbaseKeyword *keyword, SearchKeyInfo *keytype);
Within the keys of SearchKeyInfo, find the match of 

`key = keyset->Keys`: The keys in SearchKeyInfo
`key->Search->KeyWord`: This is within the set of 
`keyword->KeyWord`: This is the key of the object to find


```
key = keyset->Keys;
while(done == 0 && count < keyset->NumberOfKeys)
DbaseKeyword *done = key->DBKey;

....
ret = FetchElement(element,dbkey,dinfo);
```

## Setting up keys

### Set up SetOfSearchKeyTypes with several SearchKeyInfo

```
SetOfSearchKeyTypes 105 setofsearchkeytypes
   0 The number of Allocated Keys
     INT NumberOfAllocatedKeys Create
   1 The Number of Keys Types
     INT NumberOfKeyTypes Create
   2 The set of key types
     SearchKeyInfo KeyTypes Pointer Create Array=NumberOfKeyTypes
   DONE

keytypes = dinfo->Keys = AllocateSetOfSearchKeyTypes;

  CreateSetOfSearchKeyTypes(keytypes, 0, 0, 5, 2, 0);
  keytypes->NumberOfKeyTypes = 2;

  keyinfo = keytypes->KeyTypes;
  CreateSearchKeyInfo(keyinfo, DB_ID_SEARCH, "Search by ID", 20, 10, 0,
                      InsertMolIDKey);
  keyinfo = keytypes->KeyTypes + 1;
  CreateSearchKeyInfo(keyinfo, DB_NAME_SEARCH, "Search by Name", 20, 10, 0,
                      InsertMolNameKey);```
```

### Initializing the SetOfSearchKeys in SearchKeyInfo

```
SearchKeyInfo 104 searchkeyinfo
   0 The initial number of keys allocated
     INT InitialAllocation Create
   1 The incremental allocation
     INT AllocationIncrement Create
   2 The set of keys
     SetOfSearchKeys Keys Pointer Create
   4 Routine to fill in keyword
     FUNCTION InsertKey Create Return=void
   DONE

LOOPi(keys->NumberOfKeyTypes)
CreateSetOfSearchKeys(key->Keys, i,key->Name,
				     key->InitialAllocation,
				     key->InitialAllocation,
				     0);
	       key->Keys->NumberOfKeys = 0;


```


