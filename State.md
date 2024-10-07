* state defined as function ()
=>{
return{
}
}
> TypeScript:

* In TypeScript, noImplicitThis ensures that the this keyword is correctly typed within functions. By default, this in JavaScript can be undefined or have unexpected values when used in callbacks or nested functions. With noImplicitThis enabled, TypeScript will throw an error if this is used without an explicit type, helping to catch potential runtime bugs.
* interface UserInfo {
  name: string
  age: number
}
* interface State {
  userList: UserInfo[]
  user: UserInfo | null
}


