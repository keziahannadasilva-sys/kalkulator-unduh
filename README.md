# kalkulator-unduh
import streamlit as st

# Konfigurasi halaman
st.set_page_config(page_title="Kalkulator Estimasi Unduh", page_icon="📥")

st.title("📥 Kalkulator Estimasi Kecepatan Unduh Berkas")
st.write("Hitung perkiraan waktu unduh berkas berdasarkan ukuran file dan kecepatan internet Anda.")

# Pembagian kolom untuk input
col1, col2 = st.columns(2)

with col1:
    ukuran_file = st.number_input("Ukuran Berkas", min_value=0.01, value=1.0, step=0.5)
    satuan_file = st.selectbox("Satuan Ukuran", ["MB", "GB", "TB"])

with col2:
    kecepatan_internet = st.number_input("Kecepatan Internet (Mbps)", min_value=0.1, value=20.0, step=1.0)
    efisiensi = st.slider("Efisiensi Jaringan (%)", min_value=50, max_value=100, value=90, 
                          help="Kecepatan unduh nyata biasanya 85%-95% dari kecepatan teoritis ISP.")

# Tombol hitung
if st.button("Hitung Estimasi Waktu", type="primary"):
    # 1. Konversi ukuran berkas ke Megabytes (MB) menggunakan standar biner (1024)
    if satuan_file == "MB":
        total_mb = ukuran_file
    elif satuan_file == "GB":
        total_mb = ukuran_file * 1024
    else: # TB
        total_mb = ukuran_file * 1024 * 1024

    # 2. Konversi kecepatan internet dari Mbps (Megabits) ke MB/s (Megabytes per detik)
    # 1 Byte = 8 bits
    kecepatan_mbs = (kecepatan_internet / 8) * (efisiensi / 100)

    # 3. Hitung total waktu dalam detik
    total_detik = total_mb / kecepatan_mbs

    # 4. Konversi detik ke format Jam, Menit, Detik
    jam = int(total_detik // 3600)
    sisa_detik = total_detik % 3600
    menit = int(sisa_detik // 60)
    detik = int(sisa_detik % 60)

    # Tampilkan hasil
    st.divider()
    st.subheader("⏱️ Hasil Estimasi")
    st.success(f"**Perkiraan Waktu Unduh:** {jam} jam, {menit} menit, {detik} detik")
    st.info(f"Kecepatan transfer efektif Anda adalah sekitar **{kecepatan_mbs:.2f} MB/detik**.")