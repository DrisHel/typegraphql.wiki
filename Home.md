##Conceitos:

@Field() = determina qual o tipo do campo, que também é usado para coletar metadados do sistema de reflexão TypeScript.
***OBS: se você não declarar nada na @Field() ele reconhecerá o conteúdo como String.

Quando for passar um array de objetos é necessário declarar essa informação na @Field() da seguinte forma:

//CreateRoleImput precisa ser encapsulado por [], caso contrário não irá mostrar o Array, essa é uma configuração particular do Graphql.

@Field(() => [CreateRoleInput])     
    roles:Array<CreateRoleInput>

//Segunda forma de escrever o mesmo código:

@Field(() => [CreateRoleInput])     
    roles:CreateRoleInput[]