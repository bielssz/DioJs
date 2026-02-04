# DioJs
Sistema básico de Saldo de vitórias e nível

function ContaVitorias(vitoria, derrota){
    let saldoVitorias = vitoria - derrota;
    let nivel;
    
    if (saldoVitorias < 10){
        nivel = "Ferro";
    }
    if (saldoVitorias <= 20 && saldoVitorias >= 11){
        nivel = "Bronze";
    }
    if (saldoVitorias <= 50 && saldoVitorias >= 21){
        nivel = "Prata";
    }
    if (saldoVitorias <= 80 && saldoVitorias >= 51){
        nivel = "Ouro";
    }
    if (saldoVitorias <= 90 && saldoVitorias >= 81){
        nivel = "Diamante";
    }
    if (saldoVitorias <= 100 && saldoVitorias >= 100){
        nivel = "Lendário";
    }
    if (saldoVitorias >= 101){
        nivel = "Imortal";
    }
    
    console.log("O Herói tem de saldo de " + saldoVitorias + " está no nível de " + nivel)
}

ContaVitorias(158,84)
