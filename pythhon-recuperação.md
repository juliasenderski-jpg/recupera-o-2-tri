


```python
import streamlit as st
import requests

st.set_page_config(
    page_title="Pokédex",
    page_icon="⚡",
    layout="centered"
)

def buscar_pokemon(nome):
    url = f"https://pokeapi.co/api/v2/pokemon/{nome.strip().lower()}"

    try:
        resposta = requests.get(url, timeout=10)

        if resposta.status_code != 200:
            return None

        return resposta.json()

    except requests.RequestException:
        return None


def organizar_dados(dados):
    tipos = ", ".join(
        tipo["type"]["name"].capitalize()
        for tipo in dados["types"]
    )

    return {
        "Nome": dados["name"].capitalize(),
        "ID": dados["id"],
        "Tipo": tipos,
        "Altura": f"{dados['height'] / 10:.1f} m",
        "Peso": f"{dados['weight'] / 10:.1f} kg",
        "Imagem": dados["sprites"]["front_default"]
    }


st.title("⚡ Pokédex Interativa")
st.write("Consulte informações sobre qualquer Pokémon.")

nome = st.text_input(
    "Digite o nome do Pokémon:",
    placeholder="Exemplo: pikachu"
)

if st.button("🔎 Buscar Pokémon"):

    if not nome.strip():
        st.warning("Digite o nome de um Pokémon.")

    else:
        with st.spinner("Buscando..."):
            dados = buscar_pokemon(nome)

        if dados is None:
            st.error(
                "Pokémon não encontrado. "
                "Verifique o nome e tente novamente."
            )

        else:
            pokemon = organizar_dados(dados)

            st.success("Pokémon encontrado!")

            col1, col2 = st.columns(2)

            with col1:
                st.image(
                    pokemon["Imagem"],
                    width=220
                )

            with col2:
                st.subheader(
                    f"#{pokemon['ID']} {pokemon['Nome']}"
                )

                st.write(f"**Tipo:** {pokemon['Tipo']}")
                st.write(f"**Altura:** {pokemon['Altura']}")
                st.write(f"**Peso:** {pokemon['Peso']}")

            st.divider()

            st.subheader("📋 Informações")

            st.dataframe(
                {
                    "Informação": [
                        "Nome",
                        "ID",
                        "Tipo",
                        "Altura",
                        "Peso"
                    ],
                    "Valor": [
                        pokemon["Nome"],
                        pokemon["ID"],
                        pokemon["Tipo"],
                        pokemon["Altura"],
                        pokemon["Peso"]
                    ]
                },
                hide_index=True,
                use_container_width=True
            )
```
