# ⚡ ULTRA RÁPIDO: 10 Minutos para Ir ao Ar

> Copie, cole e execute. Sem complicações.

---

## PASSO 1: Criar Conta (2 min)

```
Abra: http://localhost:8081
Clique: Registre-se
Preencha: Email, Senha, Nome, Empresa
Clique: REGISTRAR
Faça LOGIN
```

---

## PASSO 2: Virar Super Admin (5 min)

### 2.1: Copiar UUID

```
Abra: https://app.supabase.com
Projeto: phnhdzdfykwaqxbpyhmf
Menu: Authentication → Users
Clique: Seu email
Copie: O ID grande (seu UUID)
```

### 2.2: Executar SQL

```
Ainda em: https://app.supabase.com
Menu: SQL Editor → New Query
Cole este código (substitua SEU_UUID):

DELETE FROM public.user_roles WHERE user_id = 'SEU_UUID';
INSERT INTO public.user_roles (user_id, role) VALUES ('SEU_UUID', 'superadmin');
SELECT ur.user_id, ur.role, p.email FROM public.user_roles ur JOIN public.profiles p ON ur.user_id = p.id WHERE ur.user_id = 'SEU_UUID';

Clique: ▶ Play
Veja: Linha com role = 'superadmin'
```

### 2.3: Login de Novo

```
Volte ao app: http://localhost:8081
Logout (menu superior direito)
Login de novo
Veja: Menu "⚙️ Super Admin" aparece
```

---

## PASSO 3: Deploy (3 min)

### Opção A: Vercel (Mais Fácil)

```
Abra: https://vercel.com
Clique: Sign Up (com GitHub)
Clique: Import Project
Cole URL: https://github.com/seu-usuario/seu-repo
Clique: Deploy
Pronto! App está em: seu-app.vercel.app
```

### Opção B: Netlify

```
Abra: https://netlify.com
Clique: Sign Up (com GitHub)
Clique: New site from Git
Selecione: Seu repositório
Deploy: Automático
Pronto! App está em: seu-app.netlify.app
```

---

## PRONTO! 🎉

```
✅ Super admin ativo
✅ App funcionando
✅ Sistema ao vivo
```

---

## Se Algo Der Erro

| Erro | Solução |
|------|---------|
| "Página não abre" | Verifique: http://localhost:8081 (porta pode variar) |
| "UUID não encontrado" | Faça logout e login primeiro. UUID aparece em Authentication → Users |
| "Erro ao executar SQL" | Copie UUID SEM ESPAÇOS. Substitua exatamente. |
| "Super admin não aparece" | Logout completo + Login novo |
| "Deploy não funciona" | Verifique se projeto está no GitHub |

---

## Links Importantes

```
App:      http://localhost:8081
Supabase: https://app.supabase.com
Vercel:   https://vercel.com
Netlify:  https://netlify.com
GitHub:   https://github.com
```

---

## Próximo?

Se tudo deu certo:
- [ ] Você é super admin
- [ ] App está em produção
- [ ] Sistema 100% funcional

Se quer entender mais:
- Leia: [docs/VISUAL_SUPERADMIN.md](./docs/VISUAL_SUPERADMIN.md)
- Leia: [docs/DEPLOY_CHECKLIST.md](./docs/DEPLOY_CHECKLIST.md)

---

**Tempo total: ~10 minutos** ⏱️  
**Resultado: Sistema ao vivo** 🚀
