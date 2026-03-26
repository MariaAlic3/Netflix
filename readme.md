
Texto antigo do .profile img (CSS)

/* 1. Forçamos um tamanho quadrado exato para o mobile
        width: 120px; /* ocupa toda largura da célula */
        height: 120px;
    
    /* 2. Esta propriedade mágica garante que a imagem preencha o 
       quadrado sem achatar, cortando as bordas se necessário. */
        object-fit: cover; 
    
    /* 3. Centraliza a imagem no quadrado caso ela seja cortada */
        object-position: center; 

    /* Mantemos as propriedades visuais de borda */
        display: block;
        transition: var(--transition);
        border-radius: 8px; 