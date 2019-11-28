Extending your services with the `CrudService` will give you access to a set of methods which helps you streamline your development and keep your service clean.

## Basic usage
You can start using the `CrudService` by extending you service class. The prerequisite is that you have created a Mongoose model on which you want to perform the service actions. 

```Typescript
@Injectable()
export class UserService extends CrudService<IUserModel> {
  constructor(
    @InjectModel(schemas.user)
    private readonly model: Model<IUserModel>,
  ) {
    super(model);
  }
}
```

## Create a model
This method allows you to create a model. Before the actual action is executed, the `onCreateRequest` method is called.

```Typescript
@Injectable()
export class UserService extends CrudService<IUserModel> {
  ...

  public method(user: IUser): Promise<IUserModel> {
    return this.create(user);
  }
}
```


## Create if not present
This method allows you to save a model. The provided model will either be created or saved depending on if the (_)id attribute present is already defined in the collection. Before the actual action is executed, the `onCreateRequest` method is called.

```Typescript
@Injectable()
export class UserService extends CrudService<IUserModel> {
  ...

  public method(user: IUser): Promise<IUserModel> {
    return this.createOrPatch(user);
  }
}
```

## Get model by id


```Typescript
@Injectable()
export class UserService extends CrudService<IUserModel> {
  ...

  public method(id: string): Promise<IUserModel> {
    return this.get(id);
  }
}
```

## Get many by id

```Typescript
@Injectable()
export class UserService extends CrudService<IUserModel> {
  ...

  public method(ids: string[]): Promise<IUserModel[]> {
    return this.getMany(ids);
  }
}
```

## Find by mongoose conditions

```Typescript
@Injectable()
export class UserService extends CrudService<IUserModel> {
  ...

  public method(): Promise<IUserModel[]> {
    return this.find({ name: "John", age: 23 });
  }
}
```

## Find single by mongoose conditions

```Typescript
@Injectable()
export class UserService extends CrudService<IUserModel> {
  ...

  public method(): Promise<IUserModel> {
    return this.findOne({ name: "John", age: 23 });
  }
}
```

## Overwrite model

```Typescript
@Injectable()
export class UserService extends CrudService<IUserModel> {
  ...

  public method(user: IUser): Promise<IUserModel> {
    return this.put(user);
  }
}
```

## Merge model

```Typescript
@Injectable()
export class UserService extends CrudService<IUserModel> {
  ...

  public method(user: IUser): Promise<IUserModel> {
    return this.patch(user);
  }
}
```

## Delete model

```Typescript
@Injectable()
export class UserService extends CrudService<IUserModel> {
  ...

  public method(id: string): Promise<IUserModel> {
    return this.delete(id);
  }
}
```

## Delete models by mongoose conditions

```Typescript
@Injectable()
export class UserService extends CrudService<IUserModel> {
  ...

  public method(user: IUser): Promise<IUserModel[]> {
    return this.findAndDelete({ name: "John", age: 23 });
  }
}
```

## Populate a model

```Typescript
@Injectable()
export class UserService extends CrudService<IUserModel> {
  ...

  public method(user: IUser): Promise<IUserModel> {
    return this.populate(user, ["children"], ["children.name"]);
  }
}
```

## Populate a list of models

```Typescript
@Injectable()
export class UserService extends CrudService<IUserModel> {
  ...

  public method(users: IUser[]): Promise<IUserModel[]> {
    return this.populateList(users, ["children"], ["children.name"]);
  }
}
```

## Before creating a model

```Typescript
@Injectable()
export class UserService extends CrudService<IUserModel> {
  ...

  async onCreateRequest(
    model: IUserModel,
    request?: INuRequest,
  ): Promise<IUserModel> {
    // append a smiley to the user's name
    model.name += "😉";

    return model;
  }
}
```

## Before finding models

```Typescript
@Injectable()
export class UserService extends CrudService<IUserModel> {
  ...

  async onFindRequest(request?: INuRequest): Promise<IMongoConditions> {
    // don't allow admins to be found
    return { role: { $ne: Role.ADMIN } };
  }
}
```

## Before updating a model

```Typescript
@Injectable()
export class UserService extends CrudService<IUserModel> {
  ...

  async onUpdateRequest(
    model: Partial<IUserModel>,
    request?: INuRequest,
  ): Promise<IUserModel> {
    // append a smiley to the user's name if not present
    if(!model.name.includes("😉")) {
      model.name += "😉";
    }

    return model;
  }
}
```

## Before deleting a model

```Typescript
@Injectable()
export class UserService extends CrudService<IUserModel> {
  ...

  async onDeleteRequest(
    model: IUserModel,
    request?: INuRequest,
  ): Promise<void> {
    // don't allow admins to be deleted
    if(model.role === Role.ADMIN) {
      throw new ForbiddenException("Admins may not be deleted");
    }
  }
}
```
 

