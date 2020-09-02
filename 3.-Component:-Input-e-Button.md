Nossa aplicação contém muitos inputs de formulário com o mesmo design, portanto vamos criar um component especifíco para esses inputs que será replicado quando necessário. Utilizaremos algumas bibliotecas:

InputHTMLAttributes do react. Um input do HTML contém alguns atributos padrão como placeholder, value, id, etc. O InputHTMLAttributes permite adicionar outros atributos customizados a um input, que não existem por padrão.

Nosso input sempre vai conter um ícone e um nome. Portanto vamos utilizar o InputHTMLAtributes para adicionar esses dois atributos como propriedades ao nosso component input. Para isso, criaremos uma interface, onde definiremos essas propriedades, assim como seus tipos.

Também vamos transformar nosso icone em um component, porque ele precisa mudar pra cada input que aparecer na aplicação e nos permite estiliza-lo também de forma independente. Para isso vamos utilizar a biblioteca: IconBaseProps do react-icons.

No final a interface vai ficar assim:

```tsx
interface InputProps extends InputHTMLAttributes<HTMLInputElement> {
  name: string;
  icon?: React.ComponentType<IconBaseProps>;
}
```

O useField do unform, que nos permite lidar com os inputs de formulário de uma formma mais simples.